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
 

## Kubectl
Kubectl — это инструмент командной строки для управления кластерами Kubernetes. kubectl ищет файл config в директории $HOME/.kube. Вы можете указать другие файлы [kubeconfig](https://kubernetes.io/docs/concepts/configuration/organize-cluster-access-kubeconfig/), установив переменную окружения KUBECONFIG или флаг [--kubeconfig](https://kubernetes.io/docs/concepts/configuration/organize-cluster-access-kubeconfig/) 
Наиболее распространенный способ отправки HTTP-запросов к API Kubernetes.

https://habr.com/ru/companies/flant/articles/342658/