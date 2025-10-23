1C
=========
RUS:

в var не забудьте изменить переменные, подходящие под ваш случай.

в tasks/ в нужном плейбуке замените путь к базе, путь к vars и путь к директории пользователей

команда запуска роли для Linux:

ansible-playbook -K -t TAG /etc/ansible/roles/1C_install/main.yml -l HOST

для Windows:

ansible-playbook -t TAG /etc/ansible/roles/1C_install/main.yml -l HOST --ask-pass

Теги:

а.	upo -  УПО
б.	stol - ФФ столовая
в.	spk - ФФ СПК
г.	kafe - ФФ кафе
д.	bgu2 – БГУ 2.0
е.	apteka – Аптека
ж.	zkgu – ЗКГУ
з.	dieta – Диетпитание

Их вы можете изменить в корневом main.yml

--------------
ENG:

in var, don't forget to change the variables that suit your case.

in tasks/ in the desired playbook, replace the path to the database, the path to vars, and the path to the user directory

role launch command for Linux:

ansible-playbook -K -t TAG /etc/ansible/roles/1C_install/main.yml -l HOST

for Windows:

ansible-playbook -t TAG /etc/ansible/roles/1C_install/main.yml -l HOST --ask-pass

Tags:

a. upo - UPO
b. stol - FF canteen
c. spk - FF SPK
g. kafe - FF cafe
d. bgu2 – BSU 2.0
e. apteka – Pharmacy
zh. zkgu – ZKGU
z. diet – Diet

You can change them in the root main.yml.
