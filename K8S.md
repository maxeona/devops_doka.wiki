#  Architecture K8S

Основные компоненты кластера:
* etcd -хранит всю информацию о кластере(манифесты, секреты конфигмапы и тд тп)
* API-server -центральный компонент в кластере, через него все обращаются и общаются. Единственный, кто общается с etcd.Работает по REST-API
Нужно бздить над аутентификацией и авторизацией, встроена система безопасности. Сам работает по tls по сертификатам. Так же серты используют все другие компоненты, которые с ним работают
* Controller-manager -набор контроллеров(бинарь на гоу, в который вшито множество контроллеров)
Пример:
1. *   Node controller
1. *   Replication controller
1. *   Endpoints controller 
etc
Каждый контроллер, контролирует состояние сущности, за который он отвечает.
GarbageCollector -сборщик мусора
* Scheduler - назначает PODы на ноды, учитывая:
1. * QoS
1. * Affinity/anti-affinity
1. * Reguested resources
1. * Priority class
* Kubelet -node агент, который работает НА ВСЕХ, нодах кластера. Компонент, который не работает в докер, это служба, запущенная в ос линукс.
Отдает команды docker daemon. Создает поды, следит за состоянием, пробы делает (ливенес и риднес)
kubectl get po - статус транслирует кубелет
Все компоненты Control Plane, запускаются из папки кубелетом. это статические поды, не зависят от классического флоу создания 
* Kube-proxy - управляет сетевыми правилами на нодах. Фактически реализует Service(ipvs и iptables)

![Снимок экрана от 2024-02-12 19-33-08](https://github.com/maxeona/devops_doka/assets/53625941/660aba14-3122-4670-955c-cbdd8674e2e7)

!!!ЭТА ВЕРСИЯ НЕОЧ НРАВ, Т.К НЕ ПОКАЗАНЫ КУБЕЛЕТ И КУБ ПРОКСИ НА МАСТЕР НОДЕ
![image](https://github.com/maxeona/devops_doka/assets/53625941/90fdf735-ad54-4836-98dd-aef705b653f4)


![image](https://github.com/maxeona/devops_doka/assets/53625941/a1cbd284-f28f-449c-9495-6eab1b853c76)
 

https://habr.com/ru/companies/flant/articles/342658/

## Kubectl
Kubectl — это инструмент командной строки для управления кластерами Kubernetes. kubectl ищет файл config в директории $HOME/.kube. Вы можете указать другие файлы [kubeconfig](https://kubernetes.io/docs/concepts/configuration/organize-cluster-access-kubeconfig/), установив переменную окружения KUBECONFIG или флаг [--kubeconfig](https://kubernetes.io/docs/concepts/configuration/organize-cluster-access-kubeconfig/) 
Наиболее распространенный способ отправки HTTP-запросов к API Kubernetes.

Этапы выполнения команды от kubectl до процессов в кластере:
Исходники(До лучших времен, когда я выучу го)
https://github.com/kubernetes/kubernetes/tree/701d6536a2584fbf4decdee38c81bc443d21df74/pkg/kubectl/cmd 
1) Команда
kubectl run --image=nginx --replicas=3 
                       ↓ 
2) Валидация на стороне клиента (проверка названия образа, аргументов, проверка наличия ресурса в кубе и тд .тп)
Цель: Так улучшается производительность системы — благодаря снижению ненужной нагрузки.
                       ↓ 
3) Составление HTTP-запроса, который будет отправлен в kube-apiserver. Использует генераторы - абстракцию, реализующая сериализацию.
Разобравшись, что мы хотим создать Deployment(kubectl вычисляет тип ресурса), kubectl воспользуется генератором DeploymentV1Beta1 для создания [runtime-объекта](https://github.com/kubernetes/kubernetes/blob/7650665059e65b4b22375d1e28da5306536a12fb/pkg/kubectl/run.go#L59) из предоставленных параметров. Runtime object — это обобщающий термин для ресурса.
Почти для каждой сущности, есть свой генератор. И когда kubectl вычисляет нужный, он использует определенный метод
![Снимок экрана от 2024-02-14 16-02-00](https://github.com/maxeona/devops_doka/assets/53625941/e3f64240-7e84-4511-892f-891b86c0f524)


