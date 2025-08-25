| Роль      | Права роли                      | Группы пользователей |
|-----------|---------------------------------|----------------------|
| Developer | Read/Write DEV, Read PROD       | Отдел разработки     |
| QA        | Read DEV                        | Отдел тестирования   |
| SRE       | Read/Write DEV, Read/Write PROD | SRE                  |
| Support   | Read DEV, Read PROD             | Отдел мониторинга    |


commands:

kubectl create namespace dev
kubectl create namespace prod

kubectl apply -f roles.yaml
