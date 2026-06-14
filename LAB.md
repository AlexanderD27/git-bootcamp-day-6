# LAB — день 6

## Базовая задача — `01-clean-history`

### Часть 0 — исследование пяти «грязных» коммитов

По одной строке на коммит — что он добавляет в проект:

| Коммит на `feat/rds` | Что добавляет (1 строка) |
|----------------------|--------------------------|
| `начало rds` | `в файле variables.tf добавлены переменные подключения db_name, db_username, db_password к бд RDS` |
| `wip` | `в файл terraform.tfvars заданны переменные для подключения к бд RDS` |
| `fix` | `в файле main.tf заданы данные для подсетей бд RDS resource "aws_db_subnet_group" "main" и "aws_db_instance" "main"` |
| `sg для базы` | `заданы правила безопасности для групп безопасности resource "aws_security_group_rule" "rds_ingress"` |
| `аутпут готов` | `в файле outputs.tf задынны данные для экспорта значений из модуля инфраструктуры aws_db_instance.main.endpoint` |

```bash
# команды, которыми смотрели:
# git log --oneline -5
# git show HEAD~4
# git show HEAD~3
# git show HEAD~2
# git show HEAD~1
# git show HEAD
```

### Часть 1 — `rebase -i`

Какие команды в редакторе использовали для каждого из 5 коммитов и почему:

| Исходное сообщение | Команда (`reword`/`fixup`/`squash`/…) | Зачем |
|--------------------|----------------------------------------|-------|
| начало rds | `reword` | `на этом коммите (первый) открывам редактор коммитов, где задаём сообщение для него (объединив коммиты (HEAD(4-3-2)) в которых заданны переменные, параметры и ресурс бд RDS)` |
| wip | `squash` | `вливаем данный коммит в первый (тут параметры подключения бд RDS) в редакторе коммитов`|
| fix | `fixup` | `вливаем данный коммит тоже в первый, но без редактора, грубо говоря выбрасываем его без надобности` |
| sg для базы | `reword` | `на этом коммите открывам редактор коммитов и создаем второй коммит где заданы группы безопасности и дынные для экспорта` |
| аутпут готов | `fixup` | `вливаем это  коммит во второй созданный при втором reword` |

**Чем `fixup` отличается от `squash` (одно предложение):**

> При **fixup** коммит объеденяется  предыдующим, но сообщение берется от предыдующего (грубо говоря выбрасываем его без надобности), при **squash** сообщения коммитов объединяется в редакторе коммитов.

```bash
# git log --oneline feat/rds после rebase

# git log --oneline -3
29b224b (HEAD -> feat/rds) feat(rds): add rule security group  and db endpoint
bc96273 feat(rds): add DB RDS and subnet group
e18b12c (origin/main, origin/HEAD, main) feat(outputs): expose public IP and instance ID
```

### Часть 2 — cherry-pick

- Хеш хотфикса на `main`: `f976e1e`
- Хеш cherry-pick коммита на `release/1.0`: `ac65f02`
- Почему хеши разные (2–3 предложения): `В данном случае у обоих коммитов родитель один e18b12c (origin/main, origin/HEAD) feat(outputs): expose public IP and instance ID  и diff одинаковый, но разное время создания коммитов (CommitDate), поэтому и hash по разному расчитался `

```bash
# git log --oneline release/1.0 -3
f976e1e (main) fix(compute): upgrade instance_type from t2.micro to t3.micro
e18b12c (origin/main, origin/HEAD) feat(outputs): expose public IP and instance ID
99ba77f feat(compute): add EC2 instance and key pair
```
```bash
# git log --oneline --format=fuller -1
commit f976e1e (HEAD -> main)
Author:     Alexander_D <alexander_d@gmail.com>
AuthorDate: Mon Jun 15 01:35:40 2026 +0300
Commit:     Alexander_D <alexander_d@gmail.com>
**CommitDate: Mon Jun 15 01:35:40 2026 +0300**

# git log --oneline --format=fuller release/1.0 -1
commit ac65f02 (release/1.0)
Author:     Alexander_D <alexander_d@gmail.com>
AuthorDate: Mon Jun 15 01:35:40 2026 +0300
Commit:     Alexander_D <alexander_d@gmail.com>
**CommitDate: Mon Jun 15 01:37:36 2026 +0300**
```
