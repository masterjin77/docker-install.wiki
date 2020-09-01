# docker 구성
## 기본 구조

>  /docker            --> NFS가 있으면 그걸 활용, 없으면 로컬에 만들자 
>  /docker/container --> container 생성 정보를 가진 폴더
>  /docker/volumes --> container의 Volume 정보를 가진 폴더

### [Container] registry 구조
> **- docker hub image :** 
>   hyper/registry:2.4.1
>   hyper/docker-registry-web:latest
>
> **- registry image** 
>  docker00:5000/grafana:1.0
>  docker00:5000/prometheus:1.0

### [Container] monitoring 구조 
> **- docker hub image :** 
>   grafana/grafana:latest
>   prom/prometheus:latest
>
> **- registry image** 
>  docker00:5000/grafana:1.0
>  docker00:5000/prometheus:1.0

 > **/docker/container/monitoring 폴더** 
 > - docker-compose.yml    --> container 생성 파일
 > - prometheus.yml              --> Prometheus 환경 파일
 > - grafana.ini                        --> grafana 환경 파일
 > - dashboard.json                --> grafana dashboard 파일 

> **/docker/volumes/monitoring/docker**
> - ./prometheus  --> monitoring 연동 volumn
> - ./grafana          --> monitoring 연동 volumn






> Written with [StackEdit](https://stackedit.io/).