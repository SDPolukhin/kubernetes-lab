# Практические работы 11 и 12
## Запуск проекта
Запуск проекта через `kubectl`:
```
kubectl apply -f ./manifests
```

Запуск проекта через `helm`:
```
helm install my-release ./my-web-app -n production --create-namespace
```
## Демонстрация работоспособности
### Запуск через kubectl
![Запуск](/assets/applied-manifests.png)
![Работа](/assets/manifest-deployment.png)
![Healthcheck](/assets/healthcheck.png)
### Запуск через helm
![Запуск](/assets/helm-deployment.png)
![Список сервисов и ингрессов](/assets/services-and-ingress.png)
![Описание пода](/assets/pod-describe-1.png)
![](/assets/pod-describe-2.png)
![Обновление чарта](/assets/release-upgrade.png)
