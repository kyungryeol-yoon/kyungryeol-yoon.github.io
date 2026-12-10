---
title: "[Kubernetes] OTel(OpenTelemetry) Collector - Logging"
date: 2024-06-10
tags: [kubernetes, opentelemetry, collector, logging]
description: "OpenTelemetry Collector로 쿠버네티스 로그를 수집하는 방법. 기존 수집 도구와 혼합한 Plan A, OTel 단독 Plan B 아키텍처와 배포·구성을 정리한다."
---

## 🔀 OTEL 예시 흐름:

```mermaid
graph TD
  A[Application] --> B[OTel SDK]
  B --> C[OTel Collector]
  C --> D[Logs]
  C --> E[Metrics]
  C --> F[Traces]
  D --> G[Loki]
  E --> H[Prometheus]
  F --> I[Tempo/Jaeger]
```

## Opentelemetry Collector

- 아키텍쳐는 OTel Collector와 기존의 로그 수집 도구를 혼합해 구성한 Plan A와 OTel Collector만으로 구성한 Plan B로 나눌 수 있다.

## OpenTelemetry Collector 배포 및 구성

- vi /etc/rsyslog.conf에 아래의 Code 추가

  ```conf
  *.* action(type="omfwd" target="0.0.0.0" port="54527" protocol="tcp" action.resumeRetryCount="10" queue.type="linkedList" queue.size="10000")
  ```

- syslog 및 container log

  ```yaml
  apiVersion: opentelemetry.io/v1beta1
  kind: OpenTelemetryCollector
  metadata:
    name: otel-log
  spec:
    mode: daemonset
    hostNetwork: true
    podSecurityContext:
      runAsUser: 0
      runAsGroup: 0
    tolerations:
      - operator: Exists
    volumes:
      # Typically the collector will want access to pod logs and container logs
      - name: varlogpods
        hostPath:
          path: /var/log/pods
      - name: varlibdockercontainers
        hostPath:
          path: /var/lib/docker/containers
      - name: applogs
        hostPath:
          path: /appdata/applog
    volumeMounts:
      # Mount the volumes to the collector container
      - name: varlogpods
        mountPath: /var/log/pods
        readOnly: true
      - name: varlibdockercontainers
        mountPath: /var/lib/docker/containers
        readOnly: true
      - name: applogs
        mountPath: /appdata/applog
        readOnly: true
    config:
      # This is a new configuration file - do not merge this with your metrics configuration!
      receivers:
        syslog:
          tcp:
            listen_address: '0.0.0.0:54527'
          protocol: rfc3164
          location: UTC or Asia/Seoul # specify server timezone here
          operators:
            - type: move
              from: attributes.message
              to: body
            - type: move
              from: attributes.hostname
              to: resource["hostname"]
            - type: move
              from: attributes.appname
              to: resource["daemon"]

        filelog/applog:
          include:
            - /appdata/applog/*/*/*.log
          operators:
            # Extract metadata from file path
            - type: regex_parser
              id: extract_metadata_from_filepath
              # Pod UID is not always 36 characters long
              regex: '^.*\/(?P<namespace>\S+)\/(?P<pod_name>\S+)\/(?P<log_file_name>\S+)\.log$'
              parse_from: attributes["log.file.path"]
              cache:
                size: 128 # default maximum amount of Pods per Node is 110
            # Rename attributes
            - type: move
              from: attributes["log.file.path"]
              to: resource["filename"]
            - type: move
              from: attributes.namespace
              to: resource["namespace"]
            - type: move
              from: attributes.pod_name
              to: resource["pod"]
            - type: add
              field: resource["cluster"]
              value: 'your-cluster-name'

        filelog:
          include:
            - /var/log/pods/*/*/*.log
          exclude:
            # Exclude logs from all containers named otel-collector
            - /var/log/pods/*/otel-collector/*.log
          start_at: beginning
          include_file_path: true
          include_file_name: false
          operators:
            # Find out which format is used by kubernetes
            - type: router
              id: get-format
              routes:
                - output: parser-docker
                  expr: 'body matches "^\\{"'
                - output: parser-crio
                  expr: 'body matches "^[^ Z]+ "'
                - output: parser-containerd
                  expr: 'body matches "^[^ Z]+Z"'
            # Parse CRI-O format
            - type: regex_parser
              id: parser-crio
              regex: '^(?P<time>[^ Z]+) (?P<stream>stdout|stderr) (?P<logtag>[^ ]*) ?(?P<log>.*)$'
              output: extract_metadata_from_filepath
              timestamp:
                parse_from: attributes.time
                layout_type: gotime
                layout: '2006-01-02T15:04:05.999999999Z07:00'
            # Parse CRI-Containerd format
            - type: regex_parser
              id: parser-containerd
              regex: '^(?P<time>[^ ^Z]+Z) (?P<stream>stdout|stderr) (?P<logtag>[^ ]*) ?(?P<log>.*)$'
              output: extract_metadata_from_filepath
              timestamp:
                parse_from: attributes.time
                layout: '%Y-%m-%dT%H:%M:%S.%LZ'
            # Parse Docker format
            - type: json_parser
              id: parser-docker
              output: extract_metadata_from_filepath
              timestamp:
                parse_from: attributes.time
                layout: '%Y-%m-%dT%H:%M:%S.%LZ'
            # Extract metadata from file path
            - type: regex_parser
              id: extract_metadata_from_filepath
              # Pod UID is not always 36 characters long
              regex: '^.*\/(?P<namespace>[^_]+)_(?P<pod_name>[^_]+)_(?P<uid>[a-f0-9\-]{16,36})\/(?P<container_name>[^\._]+)\/(?P<restart_count>\d+)\.log$'
              parse_from: attributes["log.file.path"]
              cache:
                size: 128 # default maximum amount of Pods per Node is 110
            # Rename attributes
            - type: move
              from: attributes["log.file.path"]
              to: resource["filename"]
            - type: move
              from: attributes.container_name
              to: resource["container"]
            - type: move
              from: attributes.namespace
              to: resource["namespace"]
            - type: move
              from: attributes.pod_name
              to: resource["pod"]
            - type: add
              field: resource["cluster"]
              value: 'your-cluster-name' # Set your cluster name here
            - type: move
              from: attributes.log
              to: body

      processors:
        attributes:
          actions:
          - action: insert
            key: loki.resource.labels
            value: hostname, daemon
        resource:
          attributes:
            - action: insert
              key: loki.format
              value: raw
            - action: insert
              key: loki.resource.labels
              value: pod, namespace, container, cluster, filename

      exporters:
        loki:
          endpoint: https://LOKI_USERNAME:ACCESS_POLICY_TOKEN@LOKI_URL/loki/api/v1/push or http://<Loki-svc>.<Loki-Namespace>.svc/loki/api/v1/push

      service:
        pipelines:
          logs:
            receivers: [syslog, filelog/applog, filelog]
            processors: [attributes, resource]
            exporters: [loki]
  ```

- 변경될 Container Log 수집 방법

  ```yaml
  apiVersion: opentelemetry.io/v1beta1
  kind: OpenTelemetryCollector
  metadata:
    name: otel-log
  spec:
    mode: daemonset
    hostNetwork: true
    volumes:
      # Typically the collector will want access to pod logs and container logs
      - name: varlogpods
        hostPath:
          path: /var/log/pods
      - name: varlibdockercontainers
        hostPath:
          path: /var/lib/docker/containers
    volumeMounts:
      # Mount the volumes to the collector container
      - name: varlogpods
        mountPath: /var/log/pods
        readOnly: true
      - name: varlibdockercontainers
        mountPath: /var/lib/docker/containers
        readOnly: true
    config:
      # This is a new configuration file - do not merge this with your metrics configuration!
      receivers:
        filelog:
          include_file_path: true
          include:
            - /var/log/pods/*/*/*.log
          operators:
            - id: container-parser
              type: container

      processors:
        resource:
          attributes:
            - action: insert
              key: loki.format
              value: raw
            - action: insert
              key: loki.resource.labels
              value: pod, namespace, container, cluster, filename

      exporters:
        loki:
          endpoint: https://LOKI_USERNAME:ACCESS_POLICY_TOKEN@LOKI_URL/loki/api/v1/push or http://<Loki-svc>.<Loki-Namespace>.svc/loki/api/v1/push

      service:
        pipelines:
          logs:
            receivers: [filelog]
            processors: [resource]
            exporters: [loki]
  ```

  > 💡 참고 : <https://opentelemetry.io/blog/2024/otel-collector-container-log-parser/>

### Receiver Configuration - Plan A

- Receiver는 Promtail 및 EventExporter로부터 Log 데이터를 받는 진입점을 위한 loki receiver를 사용한다.
- loki receiver를 사용하면 Otel Collector에 기존의 Loki가 노출하는 endpoint를 동일하게 노출시켜 기존의 Log 수집 컴포넌트들이 동일한 방법으로 OTel Collector에 Log를 보낼 수 있도록 구성할 수 있다.

### Receiver Configuration - Plan B

- Receiver는 Container Log 수집을 위한 filelog, System Log 수집을 위한 filelog, Kubernetes Event Log 수집을 위한 k8s_event 3개를 사용한다.

- Container Log는 filelog receiver로 `/var/log/pods/*/*/*.log` 경로에서 수집하고, 수집한 파일들을 기반으로 Path 및 Body를 분석해 Container명, Pod명, Namespace명 등의 정보를 추출한다.

- System Log는 별도의 filelog receiver로 `/var/log` 경로에서 수집한 dmesg, messages, secure 파일들에서 syslog_parser로 정보를 추출해 수집한다. 

- Kubernetes Event Log는 k8s_event receiver를 이용해 Kubernetes API로부터 수집한다.


### Processor Configuration

- Processor는 Log에 Kubernetes Attribute를 부착하기 위한 k8sattributes, Loki Label을 구성하기 위한 resource, OOM 방지를 위한 memory_limiter, Log를 batch성으로 전송하기 위한 batch 4개를 사용한다.

- k8sattributes Processor는 filelog로부터 수집한 Container log를 기반으로 이와 일치하는 Pod, Deployment, Cluster 등의 정보를 데이터에 부착한다.

- resource Processor는 위에서 부착한 정보를 Loki의 indexing에 필요한 Label로 변환하는 작업을 수행한다.

- batch와 memory_limiter Processor는 가공한 Log 데이터를 Export하는 방법을 제공한다.

### Exporter Configuration

- Exporter는 Log를 Loki로 전송하기 위한 loki exporter를 사용한다.

- loki의 endpoint Attribute에 loki 주소의 `/loki/api/v1/push` Path를 붙여 로그 진입점을 값으로 넣어 수집한 Log를 Loki로 전송한다.

### Pipeline Configuration

- 마지막으로 위에서 정의한 Receiver, Processor, Exporter를 순서에 맞게 조합하는 Pipeline을 정의한다.

- 특히 Processor 요소들의 배치 순서에 따라 Log를 가공하는 순서가 달라지기 때문에, 위의 순서를 준수하는 것이 중요하다.

- Loki Receiver에서 Log 데이터를 수집해 k8sattributes, resource, memory_limiter, batch 순으로 가공한 뒤, Loki Exporter를 사용해 Loki backend로 전송한다.

### Pipeline Configuration - Plan B

filelog, k8s_events Receiver에서 Log 데이터를 수집해 k8sattributes, resource, memory_limiter, batch순으로 가공한 뒤, Loki Exporter를 사용해 Loki backend로 전송한다.

## Collector 배포 모드별 구성

Node Collector(DaemonSet)·Cluster Collector(단일 Pod)·Prometheus Collector(StatefulSet)·OTLP Collector(Deployment)로 나눠 배포하는 구성과 각 receiver·exporter 설정은 [Helm으로 OTel Operator 설치하기](/observability/opentelemetry/collector/kubernetes-install-otel-operator-using-helm/#opentelemetry-operator로-opentelemetry-collector-배포하기)에 정리했다.

| Collector | 배포 형태 | 수집 대상 |
|---|---|---|
| [Node Collector](/observability/opentelemetry/collector/kubernetes-install-otel-operator-using-helm/#node-collectordaemonset) | DaemonSet | 파일 로그(filelog), 호스트 메트릭, Kubelet 메트릭 |
| [Cluster Collector](/observability/opentelemetry/collector/kubernetes-install-otel-operator-using-helm/#cluster-collectorsingle-pod) | 단일 Pod | Kubernetes 오브젝트(이벤트), 클러스터 메트릭 |
| [Prometheus Collector](/observability/opentelemetry/collector/kubernetes-install-otel-operator-using-helm/#prometheus-collectorstatefulset) | StatefulSet | Prometheus 메트릭 |
| [OTLP Collector](/observability/opentelemetry/collector/kubernetes-install-otel-operator-using-helm/#otlp-collectordeployment) | Deployment | 앱이 OTLP로 보내는 트레이스·메트릭·로그 |
