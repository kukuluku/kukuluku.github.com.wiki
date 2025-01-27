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

## Kubernetes
### Master Node<br>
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
### Worker Node<br>
  애플리케이션 컨테이너가 생성된다.
  * kube proxy
  * network plugins(calico, flannel 등)
  * kubelet
    애플리케이션 워크로드 관리

### Kubelet<br>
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

### Pod - 컨테이너를 다루는 기본 단위
  쿠버네티스 컨테이너 애플리케이션의 기본 단위. 1개 이상의 컨테이너로 구성된 컨테이너의 집합.<br>
  Pod는 여러 리눅스 네임스페이스를 공유하는 여러 컨테이너를 추상화 된 집합으로 사용하기 위해 사용.<br>
  Pod내부의 컨테이너들은 네트워크 네임스페이스 등과 같은 리눅스 네임스페이스를 공유한다.<br>
  * sidecar<br>
    Pod에 정의된 부가적인 컨테이너를 sidecar 컨테이너라 한다. sidecar는 Pod내의 다른 컨테이너와 네트워크 환경 등을 공유한다.(Nginx 컨테이너 + 설정 로드 컨테이너 + 로거 컨테이너)<br>
**Pod는 주 컨테이너와 주 컨테이너를 지원하는 사이드카 컨테이너를 포함하여 하나의 완전한 애플리케이션으로 동작한다.**

```yaml
apiVersion: v1       # 오브젝트의 API버전
kind: Pod            # 리소스의 종류
metadata:            # 리소스의 부가 정보
  name: my-nginx-pod
spec:                # 리소스 생성을 위한 자세한 정보
  containers:
  - name: my-nginx-container
    image: nginx:latest
    ports:
    - containerPort: 80
      protocol: TCP
```

### Replica Set - 일정 개수의 Pod를 유지하는 컨트롤러
Replica Set은 정해진 수의 동일한 Pod이 항상 실행 되도록 관리하는 역할. 노드 장애 등으로 Pod을 사용할 수 없다면 다른 노드에서 Pod 재생성.
* spec.replicas: 동일한 Pod을 몇 개 유지할 것인지 지정<br>
* spec.template: Pod생성 시 사용할 템플릿 지정
```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: replicaset-nginx
spec:
  replicas: 4
  selector:
    matchLabels:
      app: my-nginx-pods-label    # replicaset은 이 라벨 값으로 Pod를 찾음
  template:                       # Pod 생성 시 사용 되는 템플릿 값
    metadata:
      name: my-nginx-pod
      labels:
        app: my-nginx-pods-label
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
```
* spec.selector: replicaset이 관리하는 Pod 지정. matchLabels 외에 matchExpressions 로 표현식 형태로 정의 가능
```yaml
# app 키의 value가 my-nginx-pods-label 혹은 your-nginx-pods-label인 Pod 대상.
selector:
  matchExpressions:
    - key: app
      values:
        - my-nginx-pods-label
        - your-nginx-pods-label
      operator: In
```

### Deployment - ReplicaSet, Pod 배포를 관리
일반적인 Kubernetes 환경에서는 Deployment에 Pod와 ReplicaSet 오브젝트를 정의해서 사용한다.<br>
Deployment는 Replica Set의 상위 오브젝트이기 때문에 Deployment를 생성하면 그에 대응하는 Replica Set도 함께 생성된다.<br>
<image src=https://github.com/user-attachments/assets/37bfe65e-017f-4ef7-9b83-ee7f99e66b5d width="40%" height="30%"><br>
deployment는 업데이트 시 기존 Replica Set을 삭제하지 않고, Revision으로 보존한다. 이 Revision 값으로 rollback 가능.
```
kubectl rollout undo deployment my-nginx-deployment --to-revision=1
```
<image src=https://github.com/user-attachments/assets/a629fba0-0dc9-4ad1-b4ea-343f29642f30 width="40%" height="30%" />

**Deployment는 여러 개의 ReplicaSet을 관리하기 위한 상위 오브젝트이다. Deployment를 사용하면 ReplicaSet의 리비전 관리와 다양한 Pod의 롤링 업데이트 정책을 사용 가능하다.**
<br>
### Service - Pod를 연결하고 외부에 노출
쿠버네티스는 Deployment를 생성할 때 Pod를 외부로 노출하지 않는다. 외부에서 Pod로 접근하거나 다른 Deployment들의 Pod들이 접근하려면 Service 오브젝트가 필요하다. 핵심 기능은 아래와 같다.<br>
  * 여러 Pod에 쉽게 접근할 수 있도록 고유한 도메인 이름 부여
  * 여러 Pod에 접근할 때 요청을 분산하는 로드 밸런서 기능 수행
  * 클라우드 플랫폼의 로드 밸런서, 클러스터 노드의 포트 등을 통해 Pod를 외부로 노출한다.

### 주로 사용하는 서비스 타입<br>
  * ClusterIP 타입: Kubernetes 내부에서만 Pod에 접근할 때 사용. 외부에 Pod를 노출하지 않음
  * NodePort 타입: Pod에 접근할 수 있는 포트를 클러스터의 모든 노드에 동일하게 개방. 외부에서 Pod에 접근 가능. 랜덤 or 특정 포트 지정
  * LoadBalancer 타입: 클라우드 플랫폼에서 제공하는 로드 밸런서를 동적으로 프로비저닝 해 Pod에 연결. 외부에서 접근 가능. AWS, GCP, Azure등에서만 사용 가능
<br>

### ClusterIP 타입의 Service<br>
```yaml
apiVersion: v1
kind: Service
metadata:
  name: hostname-svc-clusterip
spec:
  ports:
    - name: web-port
      port: 8080                   # 서비스의 IP에 접근할 때 사용할 port
      targetPort: 80               # selector에서 지정한 라벨을 가진 Pod(대상)가 내부적으로 사용하는 포트(=Pod 템플릿의 containerPort)
  selector:                        # 어떤 라벨을 가진 Pod에 접근하도록 할 것인지 지정
    app: webserver
  type: ClusterIP                  # 서비스의 타입 
```
쿠버네티스는 애플리케이션이 서비스나 Pod를 쉽게 찾을 수 있도록 내부 DNS를 구동하고 있으며, Pod들은 자동으로 이 DNS를 사용하도록 설정된다.(서비스의 metadata.name:spec.ports.0.port 로 접근 가능)
<br>

### NodePort 타입의 Service
NodePort 타입의 Service는 클러스터 외부에서도 접근 가능. NodePort 타입의 Service는 ClusterIP의 기능을 포함한다.
<image src=https://github.com/user-attachments/assets/b6edfdbc-2630-4bb5-9c1d-e206981cd56d width="40%" height="40%" />
```yaml
apiVersion: v1
kind: Service
metadata:
  name: hostname-svc-nodeport
spec:
  ports:
    - name: web-port
      port: 8080
      targetPort: 80
  selector:
    app: webserver
  type: NodePort     
```

### LoadBalancer 타입의 Service
```yaml
apiVersion: v1
kind: Service
metadata:
  name: hostname-svc-lb
spec:
  ports:
    - name: web-port
      port: 80
      targetPort: 80
  selector:
    app: webserver
  type: LoadBalancer
```

### 트래픽의 분배를 결정하는 서비스 속성
```externalTrafficPolicy```는 트래픽 분배 설정을 할 수 있는 옵션이다. (Cluster/Local)
  * externalTrafficPolicy: Cluster<br>
    서비스의 기본 설정. 모든 워커 노드에서 동일한 랜덤 포트 오픈. 들어 온 요청이 다른 노드로 자유롭게 이동 가능. Pod가 죽어있더라도 다른 노드의 Pod로 자동 전달. 이 과정에서 추가적인 네트워크 hop 발생
  * externalTrafficPolicy: Local<br>
    Pod가 위치한 노드만 랜덤한 포트 오픈. 들어온 요청이 다른 노드로 가지 않고, 포드가 위치한 노드로만 전달. 노드 내에 Pod이 고르게 분산되어 있지 않을 경우, 특정 노드 Pod에 부하가 집중 되거나 적어 질 수 있음.
<br>
<image src=https://github.com/user-attachments/assets/c4cf9504-ee79-422f-a98f-cf55682e693e width="60%" height="40%" />

### ExternalName - 요청을 외부로 리다이렉트
서비스가 외부 도메인을 가르키도록 설정할 수 있음. 쿠버네티스와 별개로 존재하는 레거시 시스템에 연동해야 하는 상황에서 유용하게 사용 가능.<br>
```yaml
# k8s 내부의 Pod들이 externalname-svc(metadata.name)라는 이름으로 요청을 보내면, my.database.com(spec.externalName)에 접근.
apiVersion: v1
kind: Service
metadata:
  name: externalname-svc
spec:
  type: ExternalName
  externalName: my.database.com
```

### Namespace - 리소스를 논리적 레이어로 구분
Pod, ReplicaSet, Deployment, Service등과 같은 쿠버네티스 리소스들이 묶여 있는 하나의 그룹.<br>
각 네임스페이스의 리소스들은 논리적으로만 구분되어 있고, 물리적으로 격리되어 있지 않음.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: prod
```
* ```<서비스 이름>.<네임스페이스 이름>.svc:<포트>``` 형태로 다른 네임스페이스의 서비스에 접근 가능하다.
  ```
  curl hostname-svc-clusterip.prod.svc:8080
  ```
* node와 같이 저수준의 오브젝트는 네임스페이스에 포함되지 않는다.
  ```
  kubectl api-resources --namespaced=false
  ```

### ConfigMap, Secret
yaml 파일(애플리케이션)과 설정 값을 분리 할 수 있는 오브젝트. Config에는 설정 값을, Secret에는 노출되면 안 되는 비밀 값을 저장.

### ConfigMap
yaml파일로 정의 하거나, ```kubectl create configmap```명령어로 생성.
  ```
  kubectl create configmap <컨피그맵 이름> <설정들>
  kubectl create configmap start-k8s --from-literal k8s=kubernetes --from-literal container=docker
  ```
### ConfigMap을 Pod에서 사용하는 방법
  * ConfigMap 값을 컨테이너의 환경 변수로 사용<br>
    ```envFrom```과 ```configMapRef```항목을 지정하면, 지정된 ConfigMap의 여러 키-값을 모두 환경 변수로 불러온다.
    ```yaml
    containers:
      - name: my-webserver
        image: alicek106/rr-test:echo-hostname
        ports:
        - containerPort: 80
        envFrom:
        - configMapRef:
            name: log-level-configmap
        - configMapRef:
            name: start-k8s
    ```
    ```valueFrom```과 ```configMapKeyRef```를 사용하면 여러 키-값이 있는 ConfigMap에서 특정 데이터만 환경 변수로 가져 올 수 있다.
    ```yaml
    env:
    - name: ENV_KEYNAME_1   # 컨테이너에 새롭게 등록될 환경 변수 키
      valueFrom:
        configMapKeyRef:
          name: start-k8s   # 참조할 ConfigMap 이름
          key: k8s          # 가져올 데이터 값의 키(최종 pod 내부에서는 ENV_KEYNAME_1=kubernetes 로 환경 변수 등록)
    ```
  * ConfigMap 값을 Pod 내부의 파일로 마운트해 사용<br>
    ```containers.volumeMounts```와 ```volumes.configMap```을 사용하여 컨피그맵을 Pod 내부 파일로 마운트 할 수 있다. 
    마운트 시 컨피그맵의 키는 파일명, 값은 파일 내용이 된다.
    ```yaml
    containers:
      - name: my-webserver
        image: alicek106/rr-test:echo-hostname
        volumeMounts:
        - name: configmap-volume      # volumes에서 정의한 컨피그맵 볼륨 이름
          mountPath: /etc/config      # 컨피그맵 데이터가 위치할 경로
      volumes:
        - name: configmap-volume      # 컨피그맵 볼륨 이름
          configMap:
            name: start-k8s           # 키-값 데이터를 가져올 컨피그맵의 이름
            items:                    # 컨피그맵에서 특정 값만 가져올 때 사용(전부 가져올 땐 생략)
            - key: k8s                # k8s라는 키의 값을 가져옴
              path: k8s_fullname      # 컨테이너에 생성되는 최종 파일의 이름
    ```

  * 파일로부터 컨피그맵 생성
    ```--from-literal``` 옵션 대신 ```--from-file``` 옵션을 사용. 키의 이름을 지정하지 않으면 파일명이 키, 파일내용이 값이 된다.
    ```--from-env-file``` 옵션을 사용하면 여러 개의 키-값 데이터를 각각 
    ```
    kubectl create configmap <컨피그맵 이름> --from-file <파일 이름>
    kubectl create configmap index-file --from-file index.html
    kubectl create configmap index-file-with-key --from-file myindex=index.html
    kubectl create configmap envs --from-env-file multiple-keys.env
    ```
### Secret
  ComfigMap을 사용할 때와 동일한 옵션으로 Secret생성 가능. 키-값 부분에서 값이 base64인코딩 되어 저장됨

```yaml
spec:
  containers:
  - name: my-container
    image: busybox
    envFrom:
    - secretRef:
      name: my-password

  env:
  - name: password
    valueFrom:
      secretKeyRef:
        name: our-password
        key: pw2  
```

  * 사설 레지스트리에 접근할 때 별도의 시크릿을 통해 레지스트리에 인증한다.
  ```
  # 방법1 - docker login 후 ~/.docker/config에 인증 정보가 저장되므로, 그 파일을 사용한다.
  kubectl create secret generic registry-auth \
  --from-file=.dockerconfig.json=/root/.docker/config.json \
  --type=kubernetes.io/dockerconfigjson

  # 방법2 - 직접 로그인 인증 정보 입력
  kubectl create secret docker-registry registry-auth-by-cmd \
  --docker-username=kkkang \
  --docker-password=1234abcd \
  --docker-server=kkkang.registry.com.  # 레지스트리 주소가 필요할 때만 사용(기본은 docker.io)
  ```
  * deployment 설정
    ```yaml
      spec:
        containers:
        - name: test-container
          image: image-name
        imagePullSecrets:
        - name: registry-auth
    ```

  * kustomize를 사용하여 yaml 파일에서 secret을 분리하여 관리한다.(Secret과 ConfigMap 모두 가능)<br>
    configMapGenerator, secretGenerator
    ```yaml
    secretGenerator:
    - name: kustomize-secret
      type: kubernetes.io/tls
      files:
      - tls.crt=cert.crt
      - tls.key=cert.key
    ```

## Ingress
  외부 요청을 처리하기 위한 쿠버네티스 오브젝트. 여러 ```Deployment```를 외부에 노출할 때 ```Service```로도 구현이 가능하지만, 통합된 엔드포인트 관리등 효율적인 구현을 위해 사용. 즉 외부 요청에 대한 처리 규칙을 쿠버네티스 자체 기능으로 편하게 관리할 수 있는 것이 Ingress의 핵심 기능.<br>
  *  외부 요청의 라우팅
    특정 경로로 들어온 요청을 어떤 서비스로 전달할지 정의하는 라우팅 규칙 설정
  * 가상 호스트 기반의 요청 처리
    같은 IP에 대해 다른 도메인 이름으로 요청이 도착했을 때, 처리 방식 정의
  * SSL/TLS 보안 연결 처리
    여러 서비스로 요청을 라우팅할 때 보안 인증서 적용
<div style="display: flex; justify-content: center; align-items: center;">
<image src=https://github.com/user-attachments/assets/9b4a0345-aad8-41c4-8c0f-c960e4c3682d width="45%" height="300" />
<image src=https://github.com/user-attachments/assets/804f073d-93ac-41a5-aac0-3ed667e7ca62 width="45%" height="300" />
</div>

* 인그레스는 인그레스 컨트롤러라는 서버(Nginx, Kong 등등)와 함께 사용해야 한다.
* nginx ingress controller 설치
  ```
  kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.12.0/deploy/static/provider/cloud/deploy.yaml
  ```

## PV & PVC
쿠버네티스에서 어느 노드에서도 접근해 사용할 수 있는 PV를 사용해 데이터를 영속적으로 보관한다. Pod에 장애가 생겨 다른 노드로 옮겨가더라도 PV에 연결해 데이터를 사용 가능하다. NFS, AWS의 EBS, Ceph, GlusterFS등이 있다.<br>
쿠버네티스의 PV, PVC 두 개의 오브젝트는 Pod이 볼륨의 세부 사항을 몰라도 볼륨을 사용할 수 있도록 추상화해주는 역할을 한다.
  * PV: 실제 외부 저장소(aws EBS등)와 매치되는 추상화 된 레이어(운영자)
  * PVC: 사용자가 PV를 사용하기 위한 추상화된 레이어. PV이 PVC이 요구하는 리소스를 만족 시킬 때 연결된다.

<image src=https://github.com/user-attachments/assets/3bd79044-8f00-4df7-a49d-76f639dc935e width="70%" />
<img width="639" alt="image" src="https://github.com/user-attachments/assets/8d6afbeb-e7bc-4c16-a7bb-b86512664fe7" />

<img width="542" alt="image" src="https://github.com/user-attachments/assets/2f4af3f1-d672-4a82-81c4-efa5a891eea6" />
<br>
  * 퍼시스턴트 볼륨 클레임을 통해 볼륨을 요청할 때 볼륨 크기, 1:N 혹은 1:1 쓰기 여부, 읽기 전용 등 볼륨 요구 사항을 쿠버네티스에 전달할 수도 있다.

EBS PV
```yaml
apiVersion: v1
kind: PersistantVolume
metadata:
  name: ebs-pv
spec:
  capacity:
    storage: 5Gi           # 5GB 크기
  accessModes:
    - ReadWriteOnce.       # 하나의 Pod(혹은 인스턴스)에 마운트 될 수 있음
  awsElasticBlockStore:    # 볼륨의 종류에 따라 항목이 달라진다.
    fsType: ext4
    volumeID: <VOLUME_ID>
```
  **PV의 spec 내부 조건들은 실제 볼륨의 속성이 아니라, PVC와 매칭 시키기 위한 메타데이터이다. accessMode, 크기 외에도 storageClassName과 label selector도 사용 가능하다.<br>**
<img width="654" alt="image" src="https://github.com/user-attachments/assets/bf92f663-0b92-4d3a-b8d2-ea2716718702" />

### 퍼시스턴트 볼륨의 상태
Available -> PVC바인드: Bound -> PVC삭제: Released -> PV재 생성: Available
  * PVC가 바인드 되었던 상태에서는 PVC를 삭제해도 PV는 Released 상태가 되어 사용 불가능하다. PV도 재생성 해 주면 Available이 되어 사용 가능하다.
  * PV Reclaim Policy
    * Retain: 디폴트 설정. PVC 삭제 후 Released 전환. 데이터는 그대로 보존됨.
    * Delete: PV 사용 후 자동으로 삭제, 외부 스토리지도 가능하면 삭제함
    * Recycle: PVC이 삭제되었을 때 Available 상태로 만들어준다.(deorecated예정
)
<br>
  * Dynamic Provisioning
    PVC이 요구하는 조건과 일치하는 PV가 존재하지 않는다면 자동으로 PV와 외부 스토리지를 함께 프로비저닝하는 기능. storageClass 정보를 참고해 외부 스토리지 생성

<br>

### StatefulSet
상태를 가지는 Pod를 관리하기 위한 오브젝트. Pod에 이름에 인식이 가능한 index가 붙어 생성된다.

- [ ] Istio



