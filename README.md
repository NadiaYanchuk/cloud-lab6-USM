# Лабораторная работа №6. Балансирование нагрузки в облаке и авто-масштабирование

## Содержание

- [Описание лабораторной работы](#описание-лабораторной-работы)
- [Постановка задачи](#постановка-задачи)
- [Цель и основные этапы работы](#цель-и-основные-этапы-работы)
- [Шаг 1. Создание VPC и подсетей](#шаг-1-создание-vpc-и-подсетей)
- [Шаг 2. Создание и настройка виртуальной машины](#шаг-2-создание-и-настройка-виртуальной-машины)
- [Шаг 3. Создание AMI](#шаг-3-создание-ami)
- [Шаг 4. Создание Launch Template](#шаг-4-создание-launch-template)
- [Шаг 5. Создание Target Group](#шаг-5-создание-target-group)
- [Шаг 6. Создание Application Load Balancer](#шаг-6-создание-application-load-balancer)
- [Шаг 7. Создание Auto Scaling Group](#шаг-7-создание-auto-scaling-group)
- [Шаг 8. Тестирование Application Load Balancer](#шаг-8-тестирование-application-load-balancer)
- [Шаг 9. Тестирование Auto Scaling](#шаг-9-тестирование-auto-scaling)
- [Вывод](#вывод)
- [Веблиография](#веблиография)

## Описание лабораторной работы

В лабораторной работе рассматривается создание отказоустойчивой и масштабируемой инфраструктуры в Amazon Web Services с использованием EC2, Elastic Load Balancer, Auto Scaling и CloudWatch. В процессе работы настраивается VPC, виртуальные машины с nginx, балансировщик нагрузки и автоматическое масштабирование инстансов.

## Постановка задачи

Необходимо развернуть облачную инфраструктуру в AWS, включающую VPC с публичными и приватными подсетями, веб-сервер, Application Load Balancer и Auto Scaling Group. Также требуется настроить балансировку нагрузки, автоматическое масштабирование и выполнить нагрузочное тестирование системы.

## Цель и основные этапы работы

Целью работы является изучение сервисов AWS для балансировки нагрузки и автоматического масштабирования, а также получение практических навыков настройки отказоустойчивой инфраструктуры.
Основные этапы работы включают создание VPC и подсетей, настройку EC2-инстанса с nginx, создание AMI и Launch Template, настройку Load Balancer и Auto Scaling Group, а также проведение тестирования нагрузки и мониторинга через CloudWatch.

## Шаг 1. Создание VPC и подсетей

С 5ой лабораторной у меня уже есть: VPC, 2 public subnets, 2 private subnets, Internet Gateway, NAT Gateway, Route Tables

<img width="1052" height="261" alt="image" src="https://github.com/user-attachments/assets/6ecf0db6-40e6-4546-83a5-81d627b1d3dd" />

<img width="1052" height="328" alt="image" src="https://github.com/user-attachments/assets/46364c75-b1a8-4d52-85ee-a6a3a15e74cd" />

## Шаг 2. Создание и настройка виртуальной машины

Настроила инстанс:
Name - project-web-server
AMI - Amazon Linux 2
Instance type - t3.micro

<img width="999" height="944" alt="image" src="https://github.com/user-attachments/assets/05a68a3d-ada5-45ce-9a32-863129049107" />

В разделе Network settings:
VPC - VPC из 5 лабораторной (project-vpc)
Subnet - project-subnet-public1
Auto-assign public IP - Enable

<img width="1040" height="1068" alt="image" src="https://github.com/user-attachments/assets/aa3b4a72-645e-4cf1-b73d-477163b5632d" />

<img width="1040" height="584" alt="image" src="https://github.com/user-attachments/assets/7758c314-6dcc-45dd-b43d-f5c2eac799b8" />

Дождалась пока Status Checks виртуальной машины станут зелёными (3/3 checks passed).
<img width="1048" height="67" alt="image" src="https://github.com/user-attachments/assets/08618819-59f6-4f76-88aa-82d9e0a99326" />

## Шаг 3. Создание AMI
<img width="1048" height="656" alt="image" src="https://github.com/user-attachments/assets/fce8e005-7b69-4a56-85eb-ecc875658753" />

> **Вопрос:** Что такое image и чем он отличается от snapshot? Какие есть варианты использования AMI?
>
> **Ответ:** AMI - это шаблон виртуальной машины, содержащий операционную систему, установленные программы и настройки сервера. Snapshot отличается тем, что является только копией диска EBS без полной конфигурации инстанса. AMI используется для быстрого создания одинаковых серверов, Auto Scaling, резервного копирования, клонирования окружения и восстановления инфраструктуры.
> 
<img width="1048" height="119" alt="image" src="https://github.com/user-attachments/assets/fbc582cc-9a5f-4913-a6a1-d6933bc9a955" />

## Шаг 4. Создание Launch Template

<img width="1048" height="928" alt="image" src="https://github.com/user-attachments/assets/9f779ecd-f249-4609-90ac-5b3b503a876c" />
<img width="1048" height="76" alt="image" src="https://github.com/user-attachments/assets/a389d81c-7124-49eb-a25d-ba826f9e6468" />

> **Вопрос:** Что такое Launch Template и зачем он нужен? Чем он отличается от Launch Configuration?
>
> **Ответ:** Это шаблон конфигурации EC2-инстанса, который хранит параметры запуска: AMI, тип инстанса, security groups, ключи, monitoring и другие настройки. Он нужен для автоматического создания одинаковых инстансов в Auto Scaling Group. Launch Template отличается от Launch Configuration тем, что является более новой и гибкой версией, поддерживает новые функции AWS, версии шаблонов и расширенные настройки.

## Шаг 5. Создание Target Group

<img width="1048" height="598" alt="image" src="https://github.com/user-attachments/assets/17286f5f-e828-47b1-8f80-18594ceb744f" />

> **Вопрос:** Зачем необходим и какую роль выполняет Target Group?
>
> **Ответ:** Target Group нужна для того, чтобы Load Balancer понимал, на какие EC2-инстансы отправлять трафик. Она объединяет серверы в группу и проверяет их состояние через health checks. Load Balancer распределяет запросы только между доступными и работающими инстансами из Target Group.

## Шаг 6. Создание Application Load Balancer

<img width="1048" height="901" alt="image" src="https://github.com/user-attachments/assets/a9a4a55d-9be1-4dd1-b0c7-ac709748008a" />

<img width="1048" height="383" alt="image" src="https://github.com/user-attachments/assets/6293df3c-5cd1-4d3c-91b4-62cae672a5c8" />

Появились связи между Listeners, Rules и Target groups:
<img width="1048" height="469" alt="image" src="https://github.com/user-attachments/assets/2da59218-0ad2-4a00-8600-198679b4d3ee" />


> **Вопрос:** В чем разница между Internet-facing и Internal?
>
> **Ответ:** Internet-facing доступен из интернета и имеет публичный DNS. Internal используется только внутри VPC и недоступен извне.

> **Вопрос:** Что такое Default action и какие есть типы Default action?
>
> **Ответ:** Default action - это действие, которое Load Balancer выполняет для входящего запроса. Обычно это пересылка запроса в Target Group. Основные типы: Forward to target group, Redirect, Fixed response.

## Шаг 7. Создание Auto Scaling Group

Choose launch template:
<img width="1048" height="487" alt="image" src="https://github.com/user-attachments/assets/dbf0b1c1-2cf7-40f4-ad7f-815508d33aea" />

Choose instance launch options:
<img width="1048" height="808" alt="image" src="https://github.com/user-attachments/assets/80994c43-932c-4edf-828f-e0cfde10158e" />

> **Вопрос:** Почему для Auto Scaling Group выбираются приватные подсети?
>
> **Ответ:** Потому что инстансы не должны быть доступны напрямую из интернета. Внешний трафик проходит через Load Balancer, а сами серверы остаются защищёнными внутри VPC.

> **Вопрос:** Зачем нужна настройка: Availability Zone distribution?
>
> **Ответ:** Эта настройка распределяет инстансы между разными Availability Zones для повышения отказоустойчивости и доступности приложения.

Integrate with other services
<img width="1048" height="455" alt="image" src="https://github.com/user-attachments/assets/e518960b-1b10-4750-b5b3-983efecf1ff1" />

Configure group size and scaling
<img width="1048" height="880" alt="image" src="https://github.com/user-attachments/assets/5680b3e6-58a3-49b7-b8c1-878270a53ea9" />

> **Вопрос:** Что такое Instance warm-up period и зачем он нужен?
>
> **Ответ:** Instance warm-up period - это время, которое даётся новому инстансу на запуск и стабилизацию до того, как Auto Scaling начнёт учитывать его метрики CPU. Это помогает избежать ложного масштабирования.

## Шаг 8. Тестирование Application Load Balancer

> **Вопрос:** Какие IP-адреса вы видите и почему?
>
> **Ответ:** В ответах отображаются приватные IP-адреса или hostname разных EC2-инстансов из Auto Scaling Group. Это происходит потому, что Application Load Balancer распределяет запросы между несколькими серверами, которые находятся в разных подсетях и зонах доступности.

## Шаг 9. Тестирование Auto Scaling

> **Вопрос:** Какую роль в этом процессе сыграл Auto Scaling?
>
> **Ответ:** Auto Scaling автоматически увеличивает или уменьшает количество EC2-инстансов в зависимости от нагрузки CPU. Когда нагрузка растёт - создаются новые инстансы, когда падает - лишние удаляются. Это обеспечивает стабильную работу системы и оптимальное использование ресурсов без ручного управления.

## Вывод

В ходе выполнения лабораторной работы была спроектирована архитектура с балансировкой нагрузки и автоматическим масштабированием в AWS. Были выполнены основные шаги по созданию VPC, EC2-инстанса, Application Load Balancer, Target Group, Launch Template и Auto Scaling Group, а также проведено тестирование нагрузки через CloudWatch.

Однако в процессе настройки система не заработала полностью: при обращении к Load Balancer возникала ошибка 503 Service Temporarily Unavailable, что указывает на отсутствие доступных или “healthy” инстансов в Target Group. Несмотря на это, работа позволила на практике разобраться, как взаимодействуют между собой Load Balancer, Auto Scaling и EC2-инстансы, и какие ошибки конфигурации могут влиять на доступность сервиса.

В результате были получены практические навыки настройки отказоустойчивой облачной инфраструктуры, понимание принципов автоматического масштабирования и балансировки нагрузки, а также опыт диагностики проблем в распределённых системах AWS.

## Веблиография

1. [Amazon Web Services EC2 Documentation](https://docs.aws.amazon.com/ec2/)
2. [Amazon Elastic Load Balancing User Guide](https://docs.aws.amazon.com/elasticloadbalancing/)
3. [AWS Auto Scaling Documentation](https://docs.aws.amazon.com/autoscaling/)
4. [Amazon CloudWatch Documentation](https://docs.aws.amazon.com/cloudwatch/)
