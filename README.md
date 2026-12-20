# Репозиторий для развёртывания и конфигурирования стенда для выполнения домашнего задания по занятию "44 MySQL: Backup + Репликация"

Для развёртывания лабораторного стенда используйте следующие команды:

```
git clone https://github.com/kosogoroff/mysql_lab.git
cd mysql_lab
vagrant up
ansible-playbook -i inventory.ini playbook.yml
```

Для создания репозитория использованы следующие команды:

```
[admin_insta11@mv334 mysql_lab]$ cat > .gitignore
.vagrant/
[admin_insta11@mv334 mysql_lab]$ 
[admin_insta11@mv334 mysql_lab]$ echo "# mysql_lab" >> README.md
[admin_insta11@mv334 mysql_lab]$ 
[admin_insta11@mv334 mysql_lab]$ git init
подсказка: Using 'master' as the name for the initial branch. This default branch name
подсказка: is subject to change. To configure the initial branch name to use in all
подсказка: of your new repositories, which will suppress this warning, call:
подсказка: 
подсказка: 	git config --global init.defaultBranch <name>
подсказка: 
подсказка: Names commonly chosen instead of 'master' are 'main', 'trunk' and
подсказка: 'development'. The just-created branch can be renamed via this command:
подсказка: 
подсказка: 	git branch -m <name>
Инициализирован пустой репозиторий Git в /home/admin_insta11/mysql_lab/.git/
[admin_insta11@mv334 mysql_lab]$ 
[admin_insta11@mv334 mysql_lab]$ git add .
[admin_insta11@mv334 mysql_lab]$ 
[admin_insta11@mv334 mysql_lab]$ [admin_insta11@mv334 mysql_lab]$ ansible-playbook -i inventory.ini playbook.yml 
[WARNING]: Found both group and h

[admin_insta11@mv334 mysql_lab]$ git commit -m "first commit"
[master (корневой коммит) c855968] first commit
 13 files changed, 220 insertions(+)
 create mode 100644 .gitignore
 create mode 100644 README.md
 create mode 100644 Vagrantfile
 create mode 100644 files/02-max-connections.cnf
 create mode 100644 files/03-performance.cnf
 create mode 100644 files/04-slow-query.cnf
 create mode 100644 group_vars/master.yml
 create mode 100644 group_vars/mysql_servers.yml
 create mode 100644 group_vars/slave.yml
 create mode 100644 inventory.ini
 create mode 100644 playbook.yml
 create mode 100644 templates/01-base.cnf.j2
 create mode 100644 templates/05-binlog.cnf.j2
[admin_insta11@mv334 mysql_lab]$ 
[admin_insta11@mv334 mysql_lab]$ git branch -M main
[admin_insta11@mv334 mysql_lab]$ 
[admin_insta11@mv334 mysql_lab]$ git remote add origin https://github.com/kosogoroff/mysql_lab.git
[admin_insta11@mv334 mysql_lab]$ 
[admin_insta11@mv334 mysql_lab]$ git push -u origin main

(gnome-ssh-askpass:712479): dbind-WARNING **: 12:57:00.733: Couldn't connect to accessibility bus: Empty address ''

(gnome-ssh-askpass:712496): dbind-WARNING **: 12:57:07.714: Couldn't connect to accessibility bus: Empty address ''
Перечисление объектов: 18, готово.
Подсчет объектов: 100% (18/18), готово.
При сжатии изменений используется до 24 потоков
Сжатие объектов: 100% (15/15), готово.
Запись объектов: 100% (18/18), 3.49 КиБ | 715.00 КиБ/с, готово.
Total 18 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/kosogoroff/mysql_lab.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
[admin_insta11@mv334 mysql_lab]$ 

```
