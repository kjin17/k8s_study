# Kubernetes GPU 교육 커리큘럼: Pod의 GPU 사용과 노드 간 분산 잡

> **완료: 2026-10-22, 12절 모두 채움.** 이후로는 릴리스 노트로 바뀐 점만 점검해 해당 절을 고치고 아래 진행 기록에 남긴다.
> 시작: 2026-10-10. 한 회차에 한 절씩 `gpu/NN-<주제>.md`로 채운다. 채운 절은 `[x]`로 바꾸고 파일 링크를 단다.
> 공개된 1차 출처(Kubernetes·NVIDIA·Kubeflow·Ray·Volcano·Kueue 공식 문서, 릴리스 노트, KEP)만 쓴다.
> 주장마다 등급을 붙인다. **[근거]** 는 출처에 그대로 있는 것, **[추론]** 은 여러 출처를 엮어 직접 내린 결론이다.
> 출처 링크 옆에는 확인한 날짜를 적는다. 버전이 빨리 바뀌는 분야라 날짜 없는 주장은 믿지 않는다.

## 이 과정의 전제

- 대상: 이 리포의 10주 커리큘럼([`../curriculum-10weeks.md`](../curriculum-10weeks.md))을 마친 사람. Pod·DaemonSet·스케줄링·CRD를 안다고 본다.
- GPU 공유는 MIG·time-slicing·MPS만 다룬다. **하이퍼바이저 vGPU는 다루지 않는다**(베어메탈 또는 패스스루 GPU 노드 전제).
- 버전 기준(2026-10-10 확인): Kubernetes 지원 브랜치는 1.37·1.36·1.35, 1.34는 2026-10-27 EOL. [근거] <https://kubernetes.io/releases/>

## 각 절의 틀

모든 절은 같은 순서로 쓴다.

1. 개념: 왜 필요한가, 무엇을 푸는가
2. 그림: mermaid 한 장 이상
3. 실습: YAML과 명령, 기대 출력
4. **GPU 없이 확인하는 법**: kind + fake device plugin(확장 리소스 패치), `kubectl apply --dry-run=server`, 스케줄링만 보는 방법
5. 흔한 실수
6. 확인 문제 3개(답은 접어서)
7. 출처(링크 + 확인 날짜)

## 절 목록

### Part 1. Pod 하나가 GPU를 쓰기까지

- [x] **01. GPU를 Pod에 붙이는 원리** → [`01-gpu-pod-basics.md`](01-gpu-pod-basics.md)
  device plugin API(kubelet 등록, `ListAndWatch`, `Allocate`), 확장 리소스 `nvidia.com/gpu`의 요청/제한 규칙(정수, limits만 써도 되고 requests=limits여야 함, 오버커밋 없음), NVIDIA Container Toolkit과 CDI, containerd 런타임 설정, `RuntimeClass`.
  GPU 없이: 노드 status에 `nvidia.com/gpu` 용량을 패치해 스케줄링만 재현.
- [x] **02. NVIDIA GPU Operator 구성 요소** → [`02-gpu-operator.md`](02-gpu-operator.md)
  driver 컨테이너, container-toolkit, device-plugin, GPU Feature Discovery, NFD, DCGM·dcgm-exporter, MIG manager, validator. 어떤 순서로 뜨고 하나가 죽으면 무엇이 멈추나. 드라이버 사전 설치 노드와의 공존.
- [x] **03. GPU 노드 고르기** → [`03-gpu-node-selection.md`](03-gpu-node-selection.md)
  NFD/GFD 라벨(`nvidia.com/gpu.product`, `nvidia.com/gpu.count` 등), nodeSelector·nodeAffinity, GPU 노드 taint와 toleration, 일반 Pod가 GPU 노드를 차지하지 않게 하는 패턴, PriorityClass.
- [x] **04. GPU 나눠 쓰기: MIG·time-slicing·MPS** → [`04-gpu-sharing.md`](04-gpu-sharing.md)
  격리 수준(메모리·장애·QoS) 비교표, MIG 프로필과 single/mixed 전략, time-slicing의 `replicas` 의미와 메모리 비격리, MPS 제어 데몬. 언제 무엇을 쓰고 무엇을 하면 안 되나.
- [x] **05. DRA(Dynamic Resource Allocation)** → [`05-dra.md`](05-dra.md)
  `DeviceClass`·`ResourceClaim`·`ResourceClaimTemplate`·`ResourceSlice`, CEL로 장치 고르기, 장치 공유. device plugin 모델과 무엇이 다른가, NVIDIA DRA 드라이버 현황.
  [근거] 핵심 API가 v1.34에서 GA(<https://kubernetes.io/blog/2025/09/01/kubernetes-v1-34-dra-updates/>, 2026-10-10 확인), 공식 문서 기능 상태는 "Stable since v1.35"로 기능 게이트가 잠김(<https://kubernetes.io/docs/concepts/resource-management/dynamic-resource-allocation/>, 2026-10-10 확인).

### Part 2. 여러 노드에 걸친 분산 잡

- [x] **06. 멀티노드 분산 학습 기초** → [`06-multinode-ddp-basics.md`](06-multinode-ddp-basics.md)
  데이터 병렬(DDP)과 모델 병렬 개관, `torchrun`과 rendezvous(c10d), `MASTER_ADDR`·`WORLD_SIZE`·`RANK`, NCCL이 하는 일(all-reduce), Headless Service로 서로 찾기. 일반 `Job`(Indexed Job)만으로 2노드 DDP 띄워 보기.
- [x] **07. Kubeflow Trainer** → [`07-kubeflow-trainer.md`](07-kubeflow-trainer.md)
  v1 Training Operator의 `PyTorchJob`·`MPIJob`과 v2의 `TrainJob`·`TrainingRuntime`. 무엇이 바뀌었고 새로 시작하면 어느 쪽을 쓰나.
  [근거] 최신 릴리스는 v2.3.0, v1 계열은 v1.9.4로 유지보수 릴리스 중(<https://github.com/kubeflow/trainer/releases>, 2026-10-10 확인).
- [x] **08. KubeRay로 분산 학습·추론** → [`08-kuberay.md`](08-kuberay.md)
  `RayCluster`·`RayJob`·`RayService`의 GPU 워커 그룹, Ray Train과 Ray Serve에서 GPU 지정, 오토스케일링과 GPU 노드 비용. Kubeflow Trainer와 언제 갈리나.
- [x] **09. 갱 스케줄링과 큐: Volcano·Kueue** → [`09-gang-scheduling-queues.md`](09-gang-scheduling-queues.md)
  기본 스케줄러가 Pod를 하나씩 놓아 생기는 부분 배치 교착, all-or-nothing 배치, 큐·쿼터·선점·공정 분배. Volcano(`PodGroup`)와 Kueue(`ClusterQueue`·`LocalQueue`·`Workload`, TopologyAwareScheduling) 비교, Trainer·KubeRay와 연동.

### Part 3. 성능과 운영

- [x] **10. 노드 간 통신: RDMA·InfiniBand·GPUDirect RDMA** → [`10-rdma-gpudirect.md`](10-rdma-gpudirect.md)
  왜 TCP로는 부족한가, InfiniBand와 RoCEv2, GPUDirect RDMA, NVIDIA Network Operator(MOFED·RDMA shared device plugin·SR-IOV device plugin), Multus 보조 네트워크, Pod에서 `rdma/...` 리소스 요청.
- [x] **11. 토폴로지 인지 배치** → [`11-topology-aware-placement.md`](11-topology-aware-placement.md)
  NVLink·NVSwitch와 PCIe, NUMA, GPU-NIC 짝짓기. kubelet Topology Manager 정책(`single-numa-node` 등)·CPU Manager·Memory Manager, `nvidia-smi topo -m` 읽기, 노드 간 배치(같은 랙·같은 스위치) 힌트.
- [x] **12. 관측과 장애 대응** → [`12-observability-troubleshooting.md`](12-observability-troubleshooting.md)
  dcgm-exporter 지표와 Prometheus/Grafana, XID 오류 읽기, ECC·throttling, NCCL 디버그(`NCCL_DEBUG=INFO`, 타임아웃, hang), 잡 재시작·체크포인트와의 관계.

## 이어 볼 자료

겹치는 주제는 여기서 다시 쓰지 않고 출처나 별도 노트로 잇는다.

- 이 리포: [`../k8s-worker-components.md`](../k8s-worker-components.md)(kubelet·containerd), [`../containerd/`](../containerd/), [`../cgroup_namespace/`](../cgroup_namespace/), [`../k8s-logging-monitoring/`](../k8s-logging-monitoring/)
- 이 리포의 [`kuberay/`](../kuberay/): KubeRay 교육(08절과 겹침)
- 별도 스터디 노트(비공개): Kubeflow 스터디의 Training Operator 장(07절과 겹침), GPU·AI·LLM 인프라 커리큘럼(하드웨어·네트워크 심화, 10·11절과 겹침), NVIDIA Run:ai 가이드(09절의 스케줄러 비교에 참고)

## 공식 문서 시작점 (2026-10-10 확인)

- Kubernetes, GPU 스케줄링: <https://kubernetes.io/docs/tasks/manage-gpus/scheduling-gpus/>
- Kubernetes, device plugin: <https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/device-plugins/>
- Kubernetes, DRA: <https://kubernetes.io/docs/concepts/resource-management/dynamic-resource-allocation/>
- NVIDIA GPU Operator: <https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/>
- NVIDIA Network Operator(클라우드 오케스트레이션 문서 목록): <https://docs.nvidia.com/networking/software/cloud-orchestration/index.html>
- Kubeflow Trainer: <https://www.kubeflow.org/docs/components/trainer/>
- KubeRay: <https://docs.ray.io/en/latest/cluster/kubernetes/index.html>
- Kueue: <https://kueue.sigs.k8s.io/docs/> · Volcano: <https://volcano.sh/en/docs/>
- NCCL: <https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/>

## 진행 기록

| 날짜 | 절 | 비고 |
|------|----|------|
| 2026-10-10 | 목차 | 12절 확정, 버전 기준 확인 |
| 2026-10-10 | 01 | device plugin v0.20.1·Container Toolkit v1.20.1 기준, GPU 없이 kind+노드 status 패치 실습 |
| 2026-10-11 | 02 | GPU Operator v26.7.1 기준, CDI 기본(v25.10+)·validator 대기 사슬·GPUCluster(DRA) 구분 |
| 2026-10-12 | 03 | GFD v0.20.1 라벨 표, `Gt`/`Lt` 메모리 조건, ExtendedResourceToleration 기본 꺼짐(기록 누락분 보충) |
| 2026-10-14 | 04 | B300 MIG는 User Guide(09-11) 표엔 없고 GPU Operator 25.10 릴리스 노트·MIG 제품 페이지엔 있음(정정 반영), MPS는 여전히 실험적, MPS v3(cgroup 메모리 분할) 새로 생김 |
| 2026-10-14 | 05 | K8s 1.37 기능 게이트 단계표, NVIDIA DRA 드라이버 v0.5.1(kubernetes-sigs 이관), GPU 할당 지위가 README(미공식)와 GPU Operator 문서(GA)에서 엇갈림, 관리형 DeviceClass엔 `nvidia.com/gpu` 매핑 없음, 선점 미지원 |
| 2026-10-15 | 06 | PyTorch 2.14·NCCL 2.32.3 기준, torchrun rdzv 기본값은 static, subdomain DNS는 Ready Pod만(publishNotReadyAddresses), NCCL 기본 타임아웃 10분, 기본 Job 재시도로는 static world에 재합류 불가 |
| 2026-10-16 | 07 | Trainer v2.3.0(API alpha, 2.3 경유 필수)·v1.9.4(유지보수) 기준, PET_* 5개 주입·예약어 거절, JobSet DNS·publishNotReadyAddresses 기본 true, 잡 단위 재시작은 JobSet failurePolicy, RuntimePatches 문서 예시의 컨테이너 이름(trainer)이 기본 런타임(node)과 다름 |
| 2026-10-17 | 08 | KubeRay v1.7.1·Ray 2.59.0 기준, KubeRay는 이름이 `gpu`로 끝나거나 MIG 정규식인 limits만 `--num-gpus`로 옮김(time-slicing `gpu.shared`·DRA는 안 잡힘, 소스 추론), Ray Train V2 기본 켜짐·placement group 대기 60초·NCCL `timeout_s` 1800초, 분수 GPU는 메모리 비격리 |
| 2026-10-18 | 09 | Kueue v0.20.2(v1beta1 서비스 중단, waitForPodsReady 0.19부터 기본 켜짐·30분, 선점 기본 Never, 기본 설정에 v1 pytorchjob 꺼짐)·Volcano v1.16.0(기본 actions에 preempt·reclaim 없음, overcommit 1.2) 기준, K8s 1.37 기본 스케줄러 갱은 베타·기본 꺼짐(Job 연동 WorkloadWithJob은 알파), KubeRay Volcano 갱 minMember는 오토스케일링 시 minReplicas+1 |
| 2026-10-19 | 10 | Network Operator v26.7.1·GPU Operator v26.7.2·NCCL 2.32.3 기준, NicClusterPolicy는 이름이 `nic-cluster-policy`일 때만 처리(다른 이름은 오류 없이 `ignore`), GPUDirect RDMA 기본은 DMA-BUF(nvidia-peermem은 `driver.rdma.enabled=true` 레거시), NCCL 2.21+ RoCE GID 자동 선택이라 `NCCL_IB_GID_INDEX` 고정 금지(기록 누락분 보충, PR #13 머지 77a419f) |
| 2026-10-21 | 11 | K8s 1.37·device plugin v0.20.1·NCCL 2.32.3·PyTorch 2.14 기준, 정렬 할당(go-gpuallocator 분할 점수)은 통 GPU일 때만(time-slicing·MIG는 꺼짐), Topology Manager 거절 Pod는 재배치 없음, `torchrun --numa-binding`은 cpuset과 교집합이 비면 즉시 실패·numactl 필요, 기본 스케줄러 TAS는 1.37에서도 알파(`schedulingConstraints.topology` 1개) |
| 2026-10-22 | 12 | DCGM Exporter 4.8.4(DCGM 4.6.1)·GPU Operator v26.7.2·device plugin v0.20.1·K8s 1.37·PyTorch 2.14 기준, 기본 CSV에 ECC·스로틀링·NVLink 오류·SM_ACTIVE 없음, `XID_ERRORS`는 마지막 번호 게이지(건수는 opt-in `DCGM_EXP_XID_ERRORS_COUNT`), device plugin은 XID 13·31·43·45·68·109를 무시하고 Unhealthy에서 복구 경로 없음(plugin 재시작 필요), `ResourceHealthStatus` 1.36 베타·기본 켜짐, PyTorch Flight Recorder 2.14 기본 켜짐·덤프는 `$HOME/.cache/torch`(PVC로 빼야 함), 경보 규칙은 promtool 3.15.1로 실측 통과. **커리큘럼 완료** |
| 2026-10-23 | 09 | 최신화 점검 1회차. 기준 버전 이후 새 정식 릴리스는 Kueue v0.20.3(10-22)뿐(Ray 2.58.1·2.57.1은 옛 줄 패치). 설치 명령 v0.20.3, DRA 암묵 DeviceClass 이름 쿼터 미반영·TrainJob 동명 Workload 미입장·RayCluster minReplicas 게이트·TAS 순번 고침을 09절 머리에 덧붙임 |
| 2026-11-03 | 06 | 최신화 점검(주 1회, 직전 10-27). 10-27 이후 새 정식 릴리스: PyTorch 2.15.0(10-28)·Kueue v0.20.4(10-29)·K8s 1.37.2/1.36.6/1.35.10(10-28 패치), 그 밖(GPU Operator·device plugin·DCGM Exporter·Volcano·KubeRay·NCCL·DRA driver·JobSet)은 0개(Network Operator v26.10.0·Trainer v2.4.0은 RC). 06절 머리에 2.15 새 NCCL 구현 기본값(`nccl-legacy`·`TORCH_DIST_USE_NCCL2=0`은 다음 판 제거, 그룹당 GPU 하나 묶음·`set_device` 무시), 휠 cu132/cu134·드라이버 580, DCP 2.14 역호환 없음을 덧붙이고 실습 스크립트에 `device_id` 추가. **다음 점검으로 넘김**: 12절(새 구현의 `TORCH_NCCL_*`·Flight Recorder 적용 범위), 09절(Kueue v0.20.4: DRA 낡은 ResourceSlice 풀 집계·LimitRange 기본 DRA 요청 고침, TrainJob·PyTorchJob podset-group TAS 순번, 알파 `RayClusterHeadPodReady`), 05절(1.37.2: DRA 확장 리소스 Pod가 `NoExecute` DeviceTaintRule로 축출 안 되던 버그 고침) |
| 2026-11-10 | 12 | 최신화 점검(주 1회, 직전 11-03). 11-03 이후 새 정식 릴리스: DCGM Exporter 4.9.0(11-06)·Kueue v0.20.5(11-05)·KubeRay v1.7.2(11-06)·Ray 2.60.0(11-04)·Trainer v2.4.0(11-06)·NCCL 2.32.6(11-09)(Kueue v0.19.12·Ray 2.59.1은 옛 줄 패치), 그 밖(GPU Operator·device plugin·Volcano·JobSet·PyTorch·DRA driver)은 0개(K8s 1.38.0-beta.0·Network Operator v26.10.0-rc.7·KubeRay v1.8.0-rc.0은 사전판). 12절 머리에 4.9.0 기본 지표 이름·단위 변경(`XID_ERRORS`→`XID_ERROR`, `GPU_UTIL`→`GPU_UTIL_RATIO` 등, 옛 이름도 사용자 CSV에서 받고 단위가 바뀐 10개 필드는 옛 단위로 나올 것으로 봄(소스·시험 코드 판독, 실측 아님), NVLink는 예외일 수 있음), PyTorch 2.15 새 NCCL 구현 소스에 heartbeat 모니터 변수가 안 보이고(소스 판독, 실측 아님) Flight Recorder는 `TORCH_FR_*`로 붙음을 덧붙이고, 경보 예시 라벨 `Hostname`→`hostname` 오류를 고침(promtool 3.15.1 재시험 SUCCESS). **다음 점검으로 넘김**: 07절(Trainer v2.4.0), 08절(KubeRay v1.7.2·Ray 2.60.0), 09절(Kueue v0.20.4·v0.20.5), 05절(1.37.2 DRA DeviceTaintRule 고침), 10절(NCCL 2.32.6) |
| 2026-11-19 | 02 | 최신화 점검(주 1회, 직전 11-10). 11-10 이후 새 정식 릴리스: GPU Operator v26.7.3(11-17)·device plugin v0.20.2(11-17)·Network Operator v26.10.0(11-17, 정식)·Kueue v0.20.6(11-12)·JobSet v0.13.1(11-18)(Volcano v1.15.4·v1.14.7·Ray 2.58.2·Kueue v0.19.13은 옛 줄 패치), 그 밖(DCGM Exporter·KubeRay·Ray 최신 줄·Trainer·NCCL·PyTorch·DRA driver·K8s)은 0개. 02절 머리에 v26.7.3 기본 판 변화(Toolkit 1.20.2·device plugin/GFD 0.20.2·DCGM 4.7.0·Exporter 4.9.0·NFD 0.20.1, driver·driver manager는 그대로), Breaking(Exporter 4.9.0 지표 이름·단위, 12절로 연결), CDI 켜짐 때 `DEVICE_LIST_STRATEGY` 조정 단계 거절(ConfigMap 전략은 검사 밖, 소스 판독), 26.3→26.7 업그레이드 드라이버 Pod 삭제 고침, driver manager v0.13.0 필요 조건과 교체 시 축출을 덧붙임. **다음 점검으로 넘김**: 10절(Network Operator v26.10.0 정식·NCCL 2.32.6), 07절(Trainer v2.4.0·JobSet v0.13.1), 08절(KubeRay v1.7.2·Ray 2.60.0), 09절(Kueue v0.20.4~v0.20.6), 05절(1.37.2 DRA DeviceTaintRule 고침), 01절(device plugin v0.20.2·Toolkit 1.20.2) |
| 2026-11-26 | 08 | 최신화 점검(주 1회, 직전 11-19). 11-19 이후 새 정식 릴리스: KubeRay v1.7.3(11-23)·v1.8.0(11-26)·Ray 2.60.1(11-23)·NCCL 2.32.7(11-24)·Volcano v1.16.1(11-26)·Kueue v0.20.7(11-19)·K8s 1.37.3/1.36.7/1.35.11(11-25 패치)(Ray 2.59.2·2.57.2·Kueue v0.19.14는 옛 줄 패치), 그 밖(GPU Operator·device plugin·DCGM Exporter·Container Toolkit·DRA driver·Trainer·JobSet·PyTorch)은 0개(Kueue v0.21.0-rc.2·Network Operator v26.10.1-rc.1은 사전판). 08절 머리에 KubeRay 리포 이전(`kuberay-project/kuberay`), GPU 이름 규칙 불변(`resources.go` diff 0), authOptions 비면 `RAY_AUTH_MODE=disabled` 주입(`envFrom`으로 준 값은 덮어씀, 소스 주석), 알파 NodeLabelDelivery(`labelRefs`, 없는 라벨이면 Pod 기동 실패)·RayNodeEventForwarder(XID 이벤트 전달), `idleTerminationOptions`(Ray 2.60+), `scaleGate`, Volcano `subGroupPolicy`, WAS `v1alpha3`(K8s 1.37 필요), HTTPMode RayJob 사라지면 `Failed`, 차트 v1.8.0 `helm template` restricted 대조를 덧붙임. **다음 점검으로 넘김**: 10절(Network Operator v26.10.0 정식·NCCL 2.32.6~2.32.7), 07절(Trainer v2.4.0·JobSet v0.13.1), 09절(Kueue v0.20.4~v0.20.7·Volcano v1.16.1 DRA 전용 Pod 갱 고침), 05절(1.37.2 DRA DeviceTaintRule 고침), 01절(device plugin v0.20.2·Toolkit 1.20.2) |
| 2026-12-04 | 09 | 최신화 점검(주 1회, 직전 11-26). 11-26 이후 새 정식 릴리스: Kueue v0.21.0(11-30, 마이너)·v0.20.8(11-26)·v0.20.9(11-30)·DCGM Exporter 4.10.0(11-30)(Kueue v0.19.15·v0.19.16은 옛 줄 패치, nccl4py v0.7.0은 NCCL 본체 아님), 그 밖(GPU Operator·device plugin·Container Toolkit·Network Operator·NCCL·Trainer·JobSet·KubeRay·Ray·PyTorch·DRA driver·K8s)은 0개(Network Operator v26.10.1-rc.2·Kueue v0.21.0-rc.3은 사전판). 09절 머리에 v0.21.0 기본값 불변(`defaults.go`·`clusterqueue_types.go` diff, PyTorchJob 통합 여전히 꺼짐), CRD에서 `v1beta1` 제거·`storedVersions` 정리 필요, `DisableWaitForPodsReady` 제거가 0.23으로 밀림(본문 1.4 정정), DRA PrioritizedList·consumable capacity 베타 기본 켜짐·중복 source 기동 거절, `KueueDRADeviceFeasibility` 여전히 알파, `RayClusterHeadPodReady` 베타(KubeRay 1.3+)·RayService는 KubeRay 1.7+ 필요, 로그 레벨 2→3, 매니페스트 restricted 판독, Volcano v1.16.1 DRA 전용 Pod 갱 고침을 덧붙이고 설치 명령을 v0.21.0으로 올림. **다음 점검으로 넘김**: 12절(DCGM Exporter 4.10.0), 10절(Network Operator v26.10.0 정식·NCCL 2.32.6~2.32.7), 07절(Trainer v2.4.0·JobSet v0.13.1), 05절(1.37.2 DRA DeviceTaintRule 고침), 01절(device plugin v0.20.2·Toolkit 1.20.2), 09절 3.2 Volcano 설치 1.16.1 올림(차트 `helm template` PSA 대조 뒤) |
| 2026-12-13 | 10 | 최신화 점검(주 1회, 직전 12-04). 12-04 이후 새 정식 릴리스: Network Operator v26.10.1(12-10)·Ray 2.61.0(12-05)·Kueue v0.21.1·v0.20.10(12-10)·K8s 1.37.4/1.36.8/1.35.12(12-09 패치), 그 밖(GPU Operator·device plugin·DCGM Exporter·Container Toolkit·NCCL·Trainer·JobSet·KubeRay·PyTorch·Volcano·DRA driver)은 0개(K8s 1.38.0-rc.0·rc.1, Network Operator v26.10.1-rc.3·v27.1.0-beta.1·v26.7.2-rc.1은 사전판). 오래 넘겨 온 10절을 처리했다. 머리에 v26.7.1→v26.10.1 소스 비교(`nic-cluster-policy` 이름 규칙과 차트 기본값은 그대로, Multus `deploymentType` thin/thick enum, `operator.kubeletRootDir`, 리더 선출 갱신 마감 기본 60s로 장애 뒤 넘겨받기 약 65초, DTS `shareHostSharedMemory` 기본 false), `helm template` PSA 대조(차트는 restricted에 맞지만 피연산자 DaemonSet이 privileged·hostNetwork라 네임스페이스는 privileged 필요), 예제 JSON 쉼표 잔존, NCCL 2.32.7 기본값 불변(GID AUTO·DMABUF 1)과 2.32.6 NET/IB 고침·RAS `DIAG`를 덧붙였고, 3.1 설치·이미지 판을 v26.10.1·doca3.6.1로 올렸다. **다음 점검으로 넘김**: 12절(DCGM Exporter 4.10.0, NCCL RAS DIAG), 07절(Trainer v2.4.0·JobSet v0.13.1), 05절(1.37.2 DRA DeviceTaintRule 고침), 01절(device plugin v0.20.2·Toolkit 1.20.2), 08절(Ray 2.61.0), 09절(Kueue v0.21.1·v0.20.10, 3.2 Volcano 1.16.1 올림) |
| 2026-12-22 | 05 | 최신화 점검(주 1회, 직전 12-13). 12-13 이후 새 정식 릴리스: Kubernetes 1.38.0(12-16, 마이너)·PyTorch 2.16.0(12-17)·Kueue v0.21.2·v0.20.11(12-17)·Container Toolkit v1.20.3(12-14), 그 밖(GPU Operator·device plugin·DCGM Exporter·Network Operator·NCCL·Trainer·JobSet·KubeRay·Ray·Volcano·DRA driver)은 0개(Network Operator v26.7.2-rc.2·rc.3·v27.1.0-beta.2는 사전판). 11-03부터 넘겨 온 05절을 처리했다. 머리에 1.38 DRA 게이트 단계(`DRAConsumableCapacity`·`DRAPartitionableDevices`·`DRADeviceBindingConditions` GA, `DRAListTypeAttributes` beta 켜짐), `DRADeviceTaints`·`DRADeviceTaintRules`는 1.37 GA·미잠금이고 1.38에서 잠금(website 게이트 문서는 1.37 잠금으로 적어 소스와 어긋남), `DynamicResourceAllocation` 게이트 제거와 없는·잠긴 게이트를 주면 나는 오류(`feature_gate.go` 판독, 업그레이드 시 기동 실패는 추론), alpha `DRAPreemption`(Pod 소유·노드 국소·배타 할당만, DRA 확장 리소스·PodGroup 제외, 상태는 스케줄러 메모리뿐), 1.37.2 `NoExecute` DeviceTaintRule의 DRA 확장 리소스 Pod 축출 고침과 1.37.1 선택자 없는 규칙 동작 반전·1.38 `all: true`·빈 선택자 경고, 1.37 같은 장치 이중 할당 회귀(1.38.0 고침, 1.37.4까지 패치 기록에 없음)를 덧붙임. **다음 점검으로 넘김**: 12절(DCGM Exporter 4.10.0, NCCL RAS DIAG), 07절(Trainer v2.4.0·JobSet v0.13.1), 01절(device plugin v0.20.2·Toolkit 1.20.2~1.20.3), 08절(Ray 2.61.0), 09절(Kueue v0.21.1·v0.21.2, 3.2 Volcano 1.16.1 올림), 06절(PyTorch 2.16.0), 05절(NVIDIA DRA 드라이버가 1.38 GA 뒤 `ConsumableShares` 단계를 바꾸는지) |
| 2026-12-25 | 05 | 12-22 점검의 게이트 [추론] 줄 보충(릴리스 점검은 아님). 게이트 판정이 에뮬레이션 버전 기준이라는 단서(`--emulated-version`이 없는 kubelet은 제외)와 `DRADeviceTaintRules`→`DRADeviceTaints` 의존 검사를 v1.38.0 소스에서 읽어 덧붙임. `DRADeviceTaints=false`만 주면 의존 오류에 걸린다는 것은 추론. 기동 실패는 여전히 실측하지 않음. 다음 점검으로 넘긴 목록은 12-22 줄 그대로 |
| 2026-12-28 | 05 | 12-22 점검의 게이트 [추론] 줄 문구 정정(릴리스 점검은 아님). 1.38 업그레이드 전에 grep할 대상에 kube-controller-manager와 kubelet 실행 인자·`--config-dir`를 더함(1.33 [DRA 설정 문서](https://github.com/kubernetes/website/blob/release-1.33/content/en/docs/tasks/configure-pod-container/assign-resources/set-up-dra-cluster.md)가 게이트를 켜라고 한 네 구성 요소와 맞춤, v1.38.0 [`controllermanager.go`](https://github.com/kubernetes/kubernetes/blob/v1.38.0/cmd/kube-controller-manager/app/controllermanager.go)에서 같은 게이트 검사를 거치는 것 확인). 게이트를 켜라고 한 문서의 판을 1.34에서 1.33 이하로 바로잡음(1.34부터는 기본 켜짐). 기동 실패는 여전히 실측하지 않음. 다음 점검으로 넘긴 목록은 12-22 줄 그대로 |
| 2026-12-28 | 05 | 문구 보충(릴리스 점검은 아님). #140256을 CHANGELOG-1.38의 두 곳이 다르게 적는다는 것과 kube-proxy도 같은 게이트 목록을 쓴다는 것을 v1.38.0 소스와 대조해 덧붙임. 루트 README의 이 과정 소개를 완료로 고침. 다음 점검으로 넘긴 목록은 12-22 줄 그대로 |
| 2026-12-30 | 07 | 최신화 점검(주 1회, 직전 12-22). 12-22 이후 새 정식 릴리스는 확인한 리포 전부에서 0개(Network Operator v26.7.2-rc.3은 사전판). 11-10부터 넘겨 온 07절을 처리했다. 머리에 Trainer v2.4.0·JobSet v0.13.0 문단을 넣음: v2.3.0 차트는 `helm uninstall` 때 CRD까지 지움(v2.4.0은 `crds.keep=true` 기본), 딸린 JobSet CRD는 `helm upgrade`로 안 올라감, suspend된 MPI TrainJob은 업그레이드 뒤 재개 불가, `certManagement` 키 이름 변경, replicatedJob 이름 20자·TrainJob 이름 길이 검사, 기본 torch 이미지 2.13→2.15, MPI 이미지·자원 적용 범위와 Open MPI 5 고침, `Failed` 종결, 알파 게이트 3개(DRA·WAS·OptimizationJob, 기본 꺼짐), 설치 Job에 securityContext가 없어 PSA `restricted`에 안 맞음(차트 렌더링 판독, 클러스터 실측 아님). 3.1·4절 설치 명령을 2.4.0으로 올리고 3.1절의 LWS 설치 조건(`dataCache.lws.install`이 먼저, 없으면 `dataCache.enabled`)과 JobSet Deployment 이름을 바로잡음. JobSet v0.13.1은 따로 다루지 않음(Trainer v2.4.0 차트는 0.13.0 고정). **다음 점검으로 넘김**: 12절(DCGM Exporter 4.10.0, NCCL RAS DIAG), 01절(device plugin v0.20.2·Toolkit 1.20.2~1.20.3), 08절(Ray 2.61.0), 09절(Kueue v0.21.1·v0.21.2, 3.2 Volcano 1.16.1 올림, Trainer v2.4.0의 WAS·Volcano PodGroup 정리), 06절(PyTorch 2.16.0), 05절(NVIDIA DRA 드라이버가 1.38 GA 뒤 `ConsumableShares` 단계를 바꾸는지, TrainJob `resourceClaimsPerNode` 연결) |
