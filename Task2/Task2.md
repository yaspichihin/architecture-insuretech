## Динамическое масштабирование контейнеров

### Проблематика
- В периоды пиковой нагрузки система не справляется.
- Держать больше реплик постоянно активными экономически невыгодно.

### Решение
- Динамическое масштабирование с помощью Horizontal Pod Autoscaler (HPA).

### Задания

#### 1. Поднять локальный кластер Kubernetes в Minikube
```shell
$ minikube status

minikube
type: Control Plane
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured
```

#### 2. Активировать metrics-server
```shell
minikube addons enable metrics-server
```

#### 3. Написать манифест развёртывания (Deployment) Kubernetes
Требования для тестового приложения:
- Начальное количество реплик: 1
- Лимит памяти: "30Mi"
- CPU requests: "100m", limits: "200m"
- Health checks (liveness/readiness probes)

```shell
kubectl apply -f deployment.yaml
```

#### 4. Написать и применить манифест сервиса (Service)
Используется тип `NodePort` для прямого доступа извне кластера на порту 30080.

```shell
kubectl apply -f service.yaml
```

#### 5. Создать манифест для Horizontal Pod Autoscaler
Автоматическое масштабирование на основе утилизации памяти:
- Целевая утилизация памяти: 80%
- Минимум реплик: 1
- Максимум реплик: 10

```shell
kubectl apply -f hpa.yaml
```

#### 6. Проверка работоспособности

**Доступ к приложению:**
```shell
# Получить URL сервиса
minikube service scaletestapp-service --url

# Или через IP Minikube
minikube ip
# Открыть http://<minikube-ip>:30080
```

**Нагрузочное тестирование с Locust:**

1. Установить зависимости:
```shell
poetry install
```

2. Запустить Locust:
```shell
poetry run locust
```

3. Открыть веб-интерфейс: http://localhost:8089
   - Host: URL вашего сервиса (например: http://192.168.49.2:30080)
   - Количество пользователей: 50-100
   - Hatch rate: 2-5 пользователей в секунду

4. Мониторинг результатов:
```shell
# Проверить статус HPA
kubectl get hpa

# Проверить поды
kubectl get pods

# Открыть дашборд Kubernetes
minikube dashboard --url
```

## Скриншоты

Locust
![locust](./imgs/locust.png)

Dashboard
![dashboard](./imgs/dashboard.png)
