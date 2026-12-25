# Домашнее задание к занятию «Kubernetes. Причины появления. Команда kubectl»
Устанавливаем microk8s и создаём файл конфигурации:
```
sudo su или su или su-
apt-get update -y
dpkg --list | grep snapd - проверяем наличие snapd. Если нет, то устанавливаем через apt-get
apt-get upgrade -y
apt-get dist-upgrade -y если есть пакеты, которые не обновились
reboot
apt-get autoremove --purge -y
apt clean
snap install microk8s --classic
usermod -a -G microk8s tankist
mkdir -p ~/.kube
chown -R tankist ~/.kube
newgrp microk8s
microk8s enable storage ingress dashboard
microk8s config > ~/.kube/config
chmod 600 ~/.kube/config
echo "alias kubectl='microk8s kubectl'" >> ~/.bashrc
source ~/.bashrc
```
Редактируем файл конфигурации для доступа извне и пробрасываем его на внешний узел:
```
sudo nano /var/snap/microk8s/current/certs/csr.conf.template
```
В секцию [ alt_names ] дописываем следующие две строки:
```
IP.3 = 192.168.0.2
microk8s refresh-certs --cert server.crt
```
После чего создаём сертификат для доступа извне:
```
microk8s refresh-certs --cert server.crt
openssl x509 -in /var/snap/microk8s/current/certs/server.crt -text -noout | grep -A 1 "Subject Alternative Name"
microk8s config > ~/kubeconfig-remote
grep server: ~/kubeconfig-remote
```
Чтобы не мучиться с SSH или иными способами временно превращаем узел с microk8s в веб-сервер:
```
python3 -m http.server 8000
```
Далее через браузер переходим по ссылке
```
http://192.168.0.2:8000/kubeconfig-remote
```
Далее в powershell, так как у меня Windows 8.1, выполняем
```
mkdir $HOME\.kube -Force
```
После чего скачанный файл копируем в созданную папку через графический интерфейс Windows.</br>
Далее устанавливаем kubectl на Windows:</br>
Через ГУИ созадём папку в удобном месте, у меня D:\kubectl</br>
В браузере открываем
```
https://dl.k8s.io/release/v1.35.6/bin/windows/amd64/kubectl.exe
```
Через ГУИ перемещаем исполняемый файл в ранее созданную папку.
Прописываем путь:
```
Win+X -> Система -> Дополнительные параметры системы -> Переменные среды.
```
В верхнем подокне (переменные пользователя) находим Path (если её нет, посмотри в нижнем списке «Системные переменные»), выдели её и нажми Изменить.</br>
У меня она есть, поэтому Изменяем её.</br>
Вводим в самый конец строки следующее:
```
;D:\kubectl
```
Нажимаем ОК во всех трёх окнах.</br>
Далее снова возвращаемся в терминал Линукс на узел, где установлен microk8s и там пробрасываем порт и создаём токен:
```
microk8s kubectl patch svc kubernetes-dashboard-kong-proxy -n kubernetes-dashboard -p '{"spec": {"type": "NodePort", "ports": [{"name": "kong-proxy-tls", "port": 443, "targetPort": 8443, "nodePort": 30443}]}}'
microk8s kubectl create token default -n kube-system --duration=8760h
```
Теперь в командной строке Windows запущенной от имени Администратора выполняем финальный постоянный проброс порта:
```
netsh interface portproxy add v4tov4 listenaddress=127.0.0.1 listenport=10443 connectaddress=192.168.0.2 connectport=30443
```
Выводим список НОДов удалённо:

<img src="img/%D0%9D%D0%BE%D0%B4%D1%8B%20%D1%81%20%D1%83%D0%B4%D0%B0%D0%BB%D1%91%D0%BD%D0%BD%D0%BE%D0%B3%D0%BE%20%D0%BA%D0%BE%D0%BC%D0%BF%D1%8C%D1%8E%D1%82%D0%B5%D1%80%D0%B0.PNG" alt="Рисунок 1" width="auto" height="auto"></br>
Рисунок 1. Список НОДов.</br>
Демонстрация удалённого доступа к дашборду через браузер:

<img src="img/%D0%94%D0%B0%D1%88%D0%B1%D0%BE%D1%80%D0%B4%20%D0%BA%D0%BB%D0%B0%D1%81%D1%82%D0%B5%D1%80%D0%B0%20%D0%B8%D0%B7%20%D0%B1%D1%80%D0%B0%D1%83%D0%B7%D0%B5%D1%80%D0%B0.png" alt="Рисунок 2" width="auto" height="auto"></br>
Рисунок 2. Дашборд.</br>