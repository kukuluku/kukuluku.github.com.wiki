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
* Worker Node<br>
  애플리케이션 컨테이너가 생성된다.
  * kube proxy
  * network plugins(calico, flannel 등)
  * kubelet
    애플리케이션 워크로드 관리
![Uploading image.png…]()

- [ ] Istio



