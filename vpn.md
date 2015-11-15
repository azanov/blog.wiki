# Космический VPN для сурового фронтенда

Всем привет! С вами один из ведущих разработчиков CSSSR и просто путешественник. Уже не раз мы писали о том, что CSSSR это полностью распределенная компания. География сотрудников постепенно охватывает почти весь земной шар, и многие из нас постоянно в пути. Бывая в самых экзотических уголках вселенной, мы часто сталкиваемся с ограничениями доступа к определенным сервисам и ресурсам, будь то Github, Skype, WhatsApp или Facebook. Я решил рассказать как преодолеть эти ограничения развернув свой собственный VPN сервер, оставаясь на связи с командой и клиентами.

## Чемодан с телефонами

При поиске средств для развертывания VPN, самым важным было охватить все устройства которые оказываются в моем чемодане во время путешествий. Ноутбук (Windows + Ubuntu), iPhone, Windows Phone, Android, и с недавних пор еще и MacBook Air. В конце концов я остановился на **[SoftEther VPN](http://www.softether.org/)**, разработанным в японском университете Tsukuba. 

![](https://lh3.googleusercontent.com/proxy/xSfVUuaH2_2VlK4hFbQHEo2SCNowCF2tuyujMRZGz5FmxqEv54LJ6Yd_MR-_bHlULDoDFDbMIahHSQl8gceXn9khoUg2jYJF0m3g3q9pUr0-=w506-h466)

## Выбор сервера и страны размещения

Имея опыт использования платных VPN серверов, я хорошо понимал, что VPN должен путешествовать с тобой. Так, бессмысленно развертывать VPN в Сингапуре, если ты находишься в Европе. Путешествуя в Азии также не очень разумно использовать VPN сервера в Амстердаме или в Нью-йорке. Таким образом, помимо стабильного доступа и хорошей скорости, нужна возможность быстро развертывать VPN в другой точке галактики. 

При выборе провайдера я решил остановиться на **[DigitalOcean](https://www.digitalocean.com/)**, который за три года не подвел меня ни разу. Ребята предлогают размещение как в Европе и США, так и в Азии. Есть возможность делать образы серверов для их быстрого развертывания в новых локациях. Для VPN сервера вполне достаточно базового пакета за **5$ / месяц**, что равноценно стоимости чашки кофе в аэропорту. Новые клиенты могут воспользоваться купонами (например `ALLSSD10`), которые часто публикуют в официальном твиттере и в рекламе, или пройти по **[реферральной ссылке](https://www.digitalocean.com/?refcode=d47158e015a5)** и получить **10$** на счет.

## Устанавливаем VPN сервер

Для начала создаем новый Droplet в DigitalOcean. Я выбрал сервер за 5$ на базе Ubuntu 14 и разместил его в Нью-йорке, это заняло у меня всего 30 секунд:

![](http://i.imgur.com/RrDP1zH.png)

Первым делом обновляем пакеты:

```
apt-get update && apt-get upgrade
```

Устанавливаем зависимости:

```
apt-get install git libreadline-dev libssl-dev libncurses5-dev zlib1g-dev make checkinstall
```

Клонируем репозиторий и настраиваем проект:

```
git clone https://github.com/SoftEtherVPN/SoftEtherVPN.git
cd SoftEtherVPN\
./configure
```

После вызова `configure` нужно ответить на пару вопросов, выбрать OS и разрядность. В моем случае это Linux и x64. Теперь можно собрать проект и установить VPN сервер:

```
make
checkinstall
```

При создании пакета и установке также нужно будет ответить на пару вопросов, важный тут только самый первый, когда нужно указать имя для пакета. Я указал `csssrvpn`.

Теперь мы можем запустить наш VPN сервер:

```
vpnserver start
```

## Настройка VPN сервера

Настройку можно произвести несколькими способами:

1. Через утилиту `vpncmd`
2. Отредактировав конфигурационный файл `vpn_server.config` (не рекомендуется)
3. При помощи [SoftEther VPN Server Manager](https://www.softether.org/4-docs/1-manual/2._SoftEther_VPN_Essential_Architecture/2.4_VPN_Server_Manager) (только для Windows).

Последний способ самый крутой, интерфейс программы интуитивный и конфигурация занимает пару минут. Тем не менее, в этой статье я расскажу как сконфигурировать сервер при помощи `vpncmd`, так как не все читатели работают с Windows.

Запускаем `vpncmd`, нам будет предложено три варианта:

```
root@vpn:~/SoftEtherVPN# vpncmd
vpncmd command - SoftEther VPN Command Line Management Utility
SoftEther VPN Command Line Management Utility (vpncmd command)
Version 4.19 Build 9599   (English)
Compiled 2015/10/19 20:09:05 by yagi at pc30
Copyright (c) SoftEther VPN Project. All Rights Reserved.

By using vpncmd program, the following can be achieved.

1. Management of VPN Server or VPN Bridge
2. Management of VPN Client
3. Use of VPN Tools (certificate creation and Network Traffic Speed Test Tool)

Select 1, 2 or 3:
```

Выбираем `1. Management of VPN Server or VPN Bridge`.
