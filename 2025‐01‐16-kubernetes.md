- [x] Docker 기본 & CLI & Dockerfile
## Dockerfile
* 긴 하나의 명령어를 \를 활용하여 나눠서 가독성을 높인다.
```dockerfile
RUN apt-get install package1 \
package2 \
package3
```
* .dockerignore 파일을 구성해서 불필요한 파일을 빌드 컨텍스트에 포함하지 않는다.
* 빌드 캐시를 사용해 기존 이미지 레이어를 재사용한다.
* 가능하다면 RUN 명령어를 &&를 사용하여 하나로 묶는다. 각각의 RUN명령어는 각각 이미지의 레이어가 된다. RUN명령어를 하나로 묶으면 이미지의 레이어 개수도 줄어들 수 있다.


- [ ] [K8S overview](https://kubernetes.io/ko/docs/concepts/overview/)
* Master Node<br>
  쿠버네티스가 제대로 동작할 수 있도록 클러스터를 관리하는 역할
  * kube api server
  * kube controller manager
  * kube scheduler
  * core DNS
  * kubelet
    클러스터 컨트롤 플레인 상태 관리
  * taint
    노드에 적용되는 일종의 제한 조건. 특정 Taint가 있는 노드는 Pod스케줄링 불가능. Pod가 해당 Taint를 무시하려면 Toleration을 설정해야 한다.(혹은 Master Node에서 Taint를 제거)<br>
마스터 노드는 클러스터의 컨트롤 플레인 역할을 수행함(API 서버, etcd 스케줄러, 컨트롤러 매니저 등 실행) 일반 워크로드가 마스터 노드의 리소스를 사용하지 못하게 하여 안정성을 보장한다.
```yaml
# key=value:effect
# key: Taint 이름
# value: 추가 옵션
# effect: Taint가 Pod에 미치는 영향
# NoSchedule: Pod가 이 노드에 스케줄되지 않음
# PreferNoSchedule: 가능하면 이 노드에 스케줄하지 않음(권고)
# NoExecute: 이미 실행중인 Pod도 퇴출 될 수 있음
node-role.kubernetes.io/master=:NoSchedule
```
  * toleration
    Pod가 특정 Taint를 허용하도록 설정하는 방법. Pod에 Toleration을 설정하면 해당 Pod는 특정 Taint가 적용된 노드에도 스케줄링 될 수 있다.
```yaml
tolerations:
  - key: "node-role.kubernetes.io/master"
    operator: "Exists" or "Equal"
    value: "값"
    effect: "NoSchedule" or "PreferNoSchedule" or "NoExecute"
```
  taint와 toleration은 스케줄링 단계에서만 작동.

<br>
* Worker Node<br>
  애플리케이션 컨테이너가 생성된다.
  * kube proxy
  * network plugins(calico, flannel 등)
  * kubelet
    애플리케이션 워크로드 관리

* Kubelet<br>
  Kubernetes의 에이전트로, 각 노드(master node, worker node)에서 실행. 노드의 상태를 Kubernetes API 서버와 주기적으로 동기화하고, Pod의 생성, 삭제, 상태 유지 작업 등을 수행.<br>
스케줄링 기능이 없어, 직접 Pod를 배치하지 않는다.(스케줄러가 Pod를 배치하면 Kubelet이 해당 Pod를 실행)<br>
로컬 노드 상태만 관리하며, 클러스터 전체 상태 관리는 API서버와 컨트롤러 매니저가 담당한다.


  * In Master Node<br>
    주로 시스템 Pod 실행(etcd, API sever)
    컨트롤 플레인 클러스터 관리
    기본적으로 사용자 Pod 배치하지 않음(taint)
  * In Worker Node<br>
    사용자 애플리케이션 Pod실행
    워크로드 실행 및 관리
    Pod가 스케줄링 됨

* 

- [ ] Istio



