# deploy_composes_services

Этот репозиторий содержит Ansible role для инсталяции стека Docker_exporter Node_exporter VMAgent. 

## Getting started

```bash
git clone https://github.com/LeoAlecksey/deploy_composes_services.git
```
Поменять если необходима инсталяция на архитектуру ARM следующие строки:

```txt
deploy_composes_services\vmagent_docker_and_node_exporter\defaults\main.yml
install_monitoring_docker_compose_file: "{{ install_monitoring_app_dir }}/composes/vmagent_docker-exp_node_exp-arm.yml"

deploy_composes_services\vmagent_docker_and_node_exporter\templates\monitoring.service.j2
ExecStart=/usr/bin/docker compose -f /monitoring/composes/vmagent_docker-exp_node_exp-arm.yml up -d
```
Далее добавить роль в таску плейбука Ansible и запустить.

## Description

Данный стек зарекомендовал себя при работе на передвижных устройствах которые собирая метрики, хранят локально и отправляют на сервер Prometheus при повлении в его сети.
Перед инсталяцией следует ознакомится с репозиториями:
```
https://github.com/LeoAlecksey/composes_services
```
```
https://github.com/LeoAlecksey/docker_exporter
```
## Support and author

Alexey Andreev

## License

Read ./LICENSE in this repo.
