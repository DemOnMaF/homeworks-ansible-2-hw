# Домашнее задание к занятию "`Ansible. Часть 2`" - `Федоров Дмитрий`


### Инструкция по выполнению домашнего задания

<details>

   1. Сделайте `fork` данного репозитория к себе в Github и переименуйте его по названию или номеру занятия, например, https://github.com/имя-вашего-репозитория/git-hw или  https://github.com/имя-вашего-репозитория/7-1-ansible-hw).
   2. Выполните клонирование данного репозитория к себе на ПК с помощью команды `git clone`.
   3. Выполните домашнее задание и заполните у себя локально этот файл README.md:
      - впишите вверху название занятия и вашу фамилию и имя
      - в каждом задании добавьте решение в требуемом виде (текст/код/скриншоты/ссылка)
      - для корректного добавления скриншотов воспользуйтесь [инструкцией "Как вставить скриншот в шаблон с решением](https://github.com/netology-code/sys-pattern-homework/blob/main/screen-instruction.md)
      - при оформлении используйте возможности языка разметки md (коротко об этом можно посмотреть в [инструкции  по MarkDown](https://github.com/netology-code/sys-pattern-homework/blob/main/md-instruction.md))
   4. После завершения работы над домашним заданием сделайте коммит (`git commit -m "comment"`) и отправьте его на Github (`git push origin`);
   5. В личном кабинете прикрепите и отправьте ссылку на решение в виде md-файла в вашем Github.
   6. Любые вопросы по выполнению заданий спрашивайте в разделе “Вопросы по заданию” в личном кабинете.

</details>

Желаем успехов в выполнении домашнего задания!
   
### Дополнительные материалы, которые могут быть полезны для выполнения задания

<details>

1. [Руководство по оформлению Markdown файлов](https://gist.github.com/Jekins/2bf2d0638163f1294637#Code)

</details>

---

### Задание 1

**Выполните действия, приложите файлы с плейбуками и вывод выполнения.**

Напишите три плейбука. При написании рекомендуем использовать текстовый редактор с подсветкой синтаксиса YAML.
Плейбуки должны:

1. Скачать какой-либо архив, создать папку для распаковки и распаковать скаченный архив. Например, можете использовать  [официальный сайт](https://kafka.apache.org/community/downloads/) и зеркало Apache Kafka. При этом можно скачать как исходный код, так и бинарные файлы, запакованные в архив — в нашем задании не принципиально.

<details>

<summary>Ответ</summary>

![image](img/01.png)


```yaml
- name: Download Kafka archive and extract
  hosts: managed
  become: true
  vars:
    download_url: "https://archive.apache.org/dist/kafka/3.7.0/kafka_2.13-3.7.0.tgz"
    archive_dest: "/tmp/kafka_2.13-3.7.0.tgz"
    extract_dir: "/opt/kafka"

  tasks:
    - name: Create extraction directory
      ansible.builtin.file:
        path: "{{ extract_dir }}"
        state: directory
        mode: '0755'

    - name: Download Kafka archive
      ansible.builtin.get_url:
        url: "{{ download_url }}"
        dest: "{{ archive_dest }}"
        mode: '0644'

    - name: Extract Kafka archive
      ansible.builtin.unarchive:
        src: "{{ archive_dest }}"
        dest: "{{ extract_dir }}"
        remote_src: true
        creates: "{{ extract_dir }}/kafka_2.13-3.7.0"

```

</details>

2. Установить пакет tuned из стандартного репозитория вашей ОС. Запустить его, как демон — конфигурационный файл systemd появится автоматически при установке. Добавить tuned в автозагрузку.

<details>

<summary>Ответ</summary>

![image](img/02.png)

</details>

3. Изменить приветствие системы (motd) при входе на любое другое. Пожалуйста, в этом задании используйте переменную для задания приветствия. Переменную можно задавать любым удобным способом.

<details>

<summary>Ответ</summary>

![image](img/03.png)


```yaml
- name: Change MOTD banner
  hosts: managed
  become: true
  vars:
    custom_motd: "Welcome to {{ inventory_hostname }}. Authorized access only."

  tasks:
    - name: Write custom MOTD
      ansible.builtin.copy:
        content: "{{ custom_motd }}\n"
        dest: /etc/motd
        owner: root
        group: root
        mode: '0644'

```

</details>

---

### Задание 2

**Выполните действия, приложите файлы с модифицированным плейбуком и вывод выполнения.**

Модифицируйте плейбук из пункта 3, задания 1. В качестве приветствия он должен установить IP-адрес и hostname управляемого хоста, пожелание хорошего дня системному администратору.

<details>

<summary>Ответ</summary>

![image](img/04.png)


```yaml
- name: Enhanced MOTD with system info
  hosts: managed
  become: true
  vars:
    greeting: "Have a nice day, system administrator!"

  tasks:
    - name: Write enhanced MOTD
      ansible.builtin.copy:
        content: |
          ============================================
          Hostname : {{ ansible_hostname }}
          IP Address: {{ ansible_facts['enp0s8']['ipv4']['address'] | default('N/A') }}
          ============================================
          {{ greeting }}
          ============================================
        dest: /etc/motd
        owner: root
        group: root
        mode: '0644'
```

</details>


---

### Задание 3

**Выполните действия, приложите архив с ролью и вывод выполнения.

Ознакомьтесь со статьёй «Ansible - это вам не bash» [«Ansible - это вам не bash»](https://habr.com/ru/articles/494738/), сделайте соответствующие выводы и не используйте модули shell или command при выполнении задания.

Создайте плейбук, который будет включать в себя одну, созданную вами роль. Роль должна:

1. Установить веб-сервер Apache на управляемые хосты.
2. Сконфигурировать файл index.html c выводом характеристик каждого компьютера как веб-страницу по умолчанию для Apache. Необходимо включить CPU, RAM, величину первого HDD, IP-адрес. Используйте [Ansible facts](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_vars_facts.html) и  [jinja2-template](https://linuxways.net/centos/how-to-use-the-jinja2-template-in-ansible/). Необходимо реализовать handler: перезапуск Apache только в случае изменения файла конфигурации Apache.
3. Открыть порт 80, если необходимо, запустить сервер и добавить его в автозагрузку.
4. Сделать проверку доступности веб-сайта (ответ 200, модуль uri).

<details>

<summary>Ответ</summary>

![image](img/05.1.png)

![image](img/05.2.png)


</details>

---