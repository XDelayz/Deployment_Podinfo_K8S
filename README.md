Після підключення до bastion-сервера перевірити доступність Kubernetes API:
kubectl cluster-info

Перевірити доступні ноди: kubectl get nodes
Перевірити стан системних компонентів: kubectl get pods -n kube-system

Після перевірки роботи кластера можемо розпочати зі створення Namespace для свого застосунку

Для Podinfo: kubectl create namespace podinfo

Перевірка: kubectl get ns

Створимо Deployment:
nano deployment.yaml # код беремо з поточного репозиторію

Запускаємо: kubectl apply -f deployment.yaml
Перевірка: kubectl get deployment -n podinfo

Перевірка, що застосунок розподілився між всіма воркерами:
kubectl get pods -n podinfo -o wide

Створення Service
nano service.yaml # код беремо з поточного репозиторію

Запускаємо: kubectl apply -f service.yaml
Перевірка: kubectl get svc -n podinfo

Встановлення cert-manager через helm:

helm install cert-manager \
  oci://quay.io/jetstack/charts/cert-manager \
  --version v1.21.0 \
  --namespace cert-manager \
  --create-namespace \
  --set crds.enabled=true

Дочекаємося запуску:
kubectl get pods -n cert-manager -w

Перевіряємо Deployment:
kubectl get deployments -n cert-manager

Створюємо Production ClusterIssuer:
nano clusterissuer-prod.yaml

запуск: kubectl apply -f clusterissuer-prod.yaml
перевірка: kubectl get clusterissuer

Підключаємо сертифікат до Podinfo

відкриваєм: nano ingress-ssl.yaml
запускаєм: kubectl apply -f ingress-ssl.yaml


Додаємо  Traefik

helm repo add traefik https://traefik.github.io/charts
helm repo update

helm upgrade --install traefik traefik/traefik \
  --namespace traefik \
  --create-namespace \
  --set service.spec.type=NodePort \
  --set ports.web.nodePort=30080 \
  --set ports.websecure.nodePort=30443 \
  --set ingressClass.enabled=true \
  --set ingressClass.isDefaultClass=false \
  --set ingressClass.name=traefik \
  --set providers.kubernetesIngress.enabled=true \
  --set providers.kubernetesCRD.enabled=true \
  --wait


перевірки після встановлення
  kubectl get pods -n traefik -o wide
  kubectl get svc -n traefik
  kubectl get ingressclass

покаже порти які треба відкрити в розділі нат з внутрішніх на зовнішні 
kubectl get svc -n traefik
NAME      TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)                      AGE
traefik   NodePort   10.106.147.90   <none>        80:30080/TCP,443:30443/TCP   30s
