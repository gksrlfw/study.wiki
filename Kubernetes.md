Kubernetes

## Ingress
일반적으로 ingress 는 외부로부터 내부로 유입되는 네트워크 트래픽을 의미합니다.

쿠버네티스에는 ingress 라고 하는 리소스 오브젝트가 정의되어 있습니다. 여기에는 외부에서 쿠버네티스 클러스터 내부로 들어오는 네트워크 트래픽을 어떻게 처리할지 정의합니다. L7 에서의 요청을 처리할 수 있으며 들어오는 요청에 대한 로드 밸런싱, TLS/SSL 인증서 처리, 라우팅 등을 Ingress 에 자세히 정의할 수 있습니다.

Ingress 는 일종의 요청 관문으로, NodePort 혹은 external IP 등으로 대체할 수 있습니다. 하지만 애들은 보통 L4 (TCP, UDP) 에서 요청을 처리하며, 네트워크 요청에 대한 세부적인 처리 로직을 정의하기에는 한계가 있습니다. 

<img width="750" alt="image" src="https://user-images.githubusercontent.com/50065692/167893818-b6f730f3-2c73-4e35-bc89-d96524fc5ce0.png">


조금 더 추상화된 단계에서 요청에 대한 로직을 작성하기 위해 외부 요청에 대한 처리를 정의할 수 있는 Ingress 를 생성하고, 이를 Ingress Controller 라고 부르는 웹서버에 적용하면 각각의 어플리케이션에서 구현하지 않아도 됩니다.

### Ingress Controller
Ingress 를 사용하기 위해서는 Ingress 오브젝트와 Ingress 규칙이 적용될 서버 컨테이너인 Ingress Controller 가 필요합니다. 즉, Ingress 는 단순한 설정이고, Ingress Controller 에서 설정한 내용을 실행해줍니다. Ingress 오브젝트는 kind: Ingress 를 통해 yaml 로 간단히 정의할 수 있고, Ingress Controller 는 nginx 같은 서비스를 이용할 수 있습니다.
<img width="540" alt="image" src="https://user-images.githubusercontent.com/50065692/167893985-44872d83-3a63-491b-bbc1-098e7c341900.png">


### timeout


# Issues
운영중에 발생한 이슈들을 정리합니다.

- ingress default timeout(60s) 으로 인한 client 요청 504 timeout 발생

# References
https://blog.naver.com/alice_k106/221502890249