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
1. 1. * QoS
1. 1. * Affinity/anti-affinity
1. 1. * Reguested resources
1.      Priority class
* Kubelet
* Kube-proxy
![Снимок экрана от 2024-02-12 15-34-18](https://github.com/maxeona/devops_doka/assets/53625941/52d47011-1377-45c2-961c-246770ce5dde)

![image](https://github.com/maxeona/devops_doka/assets/53625941/a1cbd284-f28f-449c-9495-6eab1b853c76)

