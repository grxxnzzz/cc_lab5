# Лабораторная работа №5. Облачные базы данных. Amazon RDS, DynamoDB
## Студент: Зайка Григорий, группа: I2302

## Отчет по лабораторной работе

### 1. Описание лабораторной работы

#### 1.1 Постановка задачи
Ознакомление с облачными сервисами баз данных Amazon RDS и DynamoDB, приобретение практических навыков создания, настройки и работы с облачными базами данных в инфраструктуре AWS.

#### 1.2 Цель и основные этапы работы
- Создание и настройка экземпляров реляционных баз данных в Amazon RDS
- Изучение и применение Read Replicas для повышения производительности
- Подключение к БД с виртуальной машины EC2 и выполнение CRUD операций
- Ознакомление с NoSQL базой данных DynamoDB

### 2. Практическая часть

#### 2.1 Шаг 1. Подготовка среды (VPC/подсети/SG)

**Выполненные действия:**

1. **Создание VPC:**
   - Использован мастер создания VPC
   - Название: `project-lab5-vpc`
   - CIDR: `10.0.0.0/16`
   - 2 публичные подсети: `10.0.0.0/20`, `10.0.16.0/20`
   - 2 приватные подсети: `10.0.128.0/20`, `10.0.144.0/20`

![](screenshots/1.png)

2. **Создание групп безопасности:**
   - `lab5-web-security-group`:
     - Входящий HTTP (80) от 0.0.0.0/0
     - Входящий SSH (22) от моего IP
   - `db-mysql-security-group`:
     - Входящий MySQL (3306) от `lab5-web-security-group`

![](screenshots/2.png)

3. **Настройка исходящего трафика:**
   - Добавлено правило в `web-security-group` для исходящего MySQL трафика к `db-mysql-security-group`

![](screenshots/3.png)

#### 2.2 Шаг 2. Развертывание Amazon RDS

**Выполненные действия:**

1. **Создание Subnet Group:**
   - Название: `project-rds-subnet-group`
   - Выбраны 2 приватные подсети из разных AZ

![](screenshots/4.png)
   
> **Вопрос:** Что такое Subnet Group? И зачем необходимо создавать Subnet Group для базы данных?

> **Ответ на вопрос:** Subnet Group определяет, в каких подсетях может быть размещена база данных RDS. Это необходимо для обеспечения отказоустойчивости и распределения нагрузки.

2. **Создание экземпляра RDS:**
   - Engine: MySQL 8.0.42
   - Template: Free tier
   - Single-AZ deployment
   - DB instance identifier: `project-rds-mysql-prod`
   - Master username: `admin`
   - Master password: <details>`weewga6buk2YEAY`</details>
   - Instance class: `db.t3.micro`
   - Storage: gp3, 20 GB с autoscaling до 100 GB
   - VPC: `project-lab5-vpc`
   - Subnet group: `project-rds-subnet-group`
   - Public access: No
   - Security group: `db-mysql-security-group`
   - Initial database name: `project_db`

![](screenshots/5.png)

3. **Endpoint базы данных:** `project-rds-mysql-prod.cp0k2s8ymd5s.eu-central-1.rds.amazonaws.com`

![](screenshots/6.png)

#### 2.3 Шаг 3. Создание виртуальной машины EC2

**Выполненные действия:**

1. Создан EC2 instance в публичной подсети VPC
2. Использована группа безопасности `web-security-group`
3. В User Data добавлен скрипт для установки MySQL клиента:

```bash
#!/bin/bash
dnf update -y
dnf install -y mariadb105
```

![](screenshots/7.png)

#### 2.4 Шаг 4. Подключение к базе данных и выполнение операций

**Выполненные действия:**

1. **Подключение к RDS:**
```bash
mysql -h project-rds-mysql-prod.cp0k2s8ymd5s.eu-central-1.rds.amazonaws.com -u admin -pweewga6buk2YEAY
```

2. **Создание таблиц:**
```sql
USE project_db;

-- Таблица пользователей
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    email VARCHAR(100) NOT NULL UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Таблица задач
CREATE TABLE tasks (
    id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    description TEXT,
    user_id INT,
    status ENUM('pending', 'in_progress', 'completed') DEFAULT 'pending',
    priority ENUM('low', 'medium', 'high') DEFAULT 'medium',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

![](screenshots/8.png)

3. **Вставка данных:**
```sql
-- Добавление пользователей
INSERT INTO users (username, email) VALUES 
('alice', 'alice@example.com'),
('bob', 'bob@example.com'),
('charlie', 'charlie@example.com');

-- Добавление задач
INSERT INTO tasks (title, description, user_id, status, priority) VALUES 
('Завершить отчет', 'Подготовить квартальный отчет для руководства', 1, 'pending', 'high'),
('Изучить AWS RDS', 'Познакомиться с облачными базами данных', 2, 'in_progress', 'medium'),
('Создать презентацию', 'Подготовить слайды для встречи', 1, 'completed', 'medium'),
('Написать код', 'Реализовать новый функционал', 3, 'pending', 'high'),
('Протестировать приложение', 'Провести unit-тестирование', 2, 'pending', 'low'),
('Оптимизировать базу данных', 'Улучшить производительность запросов', 3, 'in_progress', 'high');
```

4. **Выполнение запросов:**
```sql
-- SELECT с JOIN
SELECT 
    u.username,
    t.title,
    t.status,
    t.priority,
    t.created_at
FROM tasks t
JOIN users u ON t.user_id = u.id
ORDER BY t.priority DESC, t.created_at DESC;

-- Агрегирующий запрос
SELECT 
    u.username,
    COUNT(t.id) as total_tasks,
    SUM(CASE WHEN t.status = 'completed' THEN 1 ELSE 0 END) as completed_tasks
FROM users u
LEFT JOIN tasks t ON u.id = t.user_id
GROUP BY u.id, u.username;
```

![](screenshots/9.png)

#### 2.5 Шаг 5. Создание Read Replica

**Выполненные действия:**

1. Создана Read Replica с именем `project-rds-mysql-read-replica`
2. Использованы те же настройки: db.t3.micro, gp3 storage
3. Security group: `db-mysql-security-group`

![](screenshots/10.png)

**Эксперименты и ответы на вопросы:**

1. **Подключение к реплике и чтение данных:**
```bash
mysql -h project-rds-mysql-read-replica.cp0k2s8ymd5s.eu-central-1.rds.amazonaws.com -u admin -pweewga6buk2YEAY
```

```sql
USE project_db;
SELECT * FROM tasks;
```
**Результат:** Видны все данные из основной базы. Это происходит потому, что реплика постоянно синхронизируется с мастером через механизм репликации.

![](screenshots/11.png)

2. **Попытка записи на реплике:**
```sql
INSERT INTO tasks (title, user_id) VALUES ('Новая задача на реплике', 1);
```
**Результат:** Ошибка - "The MySQL server is running with the --read-only option so it cannot execute this statement"

**Ответ:** Запись на Read Replica невозможна, потому что реплика работает в режиме "только для чтения" для обеспечения целостности данных и предотвращения конфликтов репликации.

![](screenshots/12.png)

3. **Добавление записи на мастере и проверка на реплике:**
```sql
-- На мастере
INSERT INTO tasks (title, user_id) VALUES ('Задача добавленная на мастере', 2);

-- На реплике (через несколько секунд)
SELECT * FROM tasks WHERE title = 'Задача добавленная на мастере';
```
**Результат:** Новая запись появилась на реплике.

**Ответ:** Новая запись отобразилась на реплике благодаря асинхронной репликации, которая передает изменения с мастера на реплику с небольшой задержкой.

![](screenshots/13.png)

4. **Объяснение назначения Read Replicas:**
   - **Повышение производительности:** Разгрузка мастера от read-запросов
   - **Географическое распределение:** Размещение реплик ближе к пользователям
   - **Аварийное восстановление:** Резервная копия для чтения при проблемах с мастером
   - **Аналитика и отчетность:** Выполнение тяжелых аналитических запросов без нагрузки на основную БД

#### 2.6 Шаг 6. Подключение приложения к базе данных

Простое CRUD приложение на Python с Flask для управления задачами (todos), которое использует RDS master для записи и read replica для чтения.

### Шаг 6a: Развертывание CRUD приложения

#### 1. Архитектура приложения

```
EC2 Instance (Python Flask App)
├── Запись (CREATE, UPDATE, DELETE) → RDS Master Endpoint
└── Чтение (SELECT) → RDS Read Replica Endpoint
```

#### 2. Подготовка на EC2 instance

```bash
# Подключение к EC2
ssh -i "student-key-k22.pem" ec2-user@ec2-3-65-227-27.eu-central-1.compute.amazonaws.com

# Установка зависимостей
sudo dnf update -y
sudo dnf install -y python3 python3-pip
pip3 install flask pymysql
```

![](screenshots/14.png)

#### 3. Структура приложения

```bash
# Создаем структуру папок
mkdir -p ~/todo-app/templates
cd ~/todo-app
```

#### 4. Код приложения

**app.py** (основное приложение):
```python
from flask import Flask, render_template, request, redirect, url_for, jsonify
import pymysql
import os
from datetime import datetime

app = Flask(__name__)

# Конфигурация базы данных
class DatabaseConfig:
    # Master RDS (для записи)
    MASTER_HOST = 'project-rds-mysql-prod.cp0k2s8ymd5s.eu-central-1.rds.amazonaws.com'
    # Read Replica (для чтения)
    REPLICA_HOST = 'project-rds-mysql-read-replica.cp0k2s8ymd5s.eu-central-1.rds.amazonaws.com'
    USER = 'admin'
    PASSWORD = 'weewga6buk2YEAY'
    DATABASE = 'project_db'
    PORT = 3306

def get_db_connection(is_write=False):
    """Получить соединение с базой данных"""
    host = DatabaseConfig.MASTER_HOST if is_write else DatabaseConfig.REPLICA_HOST
    try:
        connection = pymysql.connect(
            host=host,
            user=DatabaseConfig.USER,
            password=DatabaseConfig.PASSWORD,
            database=DatabaseConfig.DATABASE,
            port=DatabaseConfig.PORT,
            cursorclass=pymysql.cursors.DictCursor
        )
        return connection
    except Exception as e:
        print(f"Database connection error: {e}")
        return None

@app.route('/')
def index():
    """Главная страница - отображение всех задач"""
    connection = get_db_connection(is_write=False)  # Используем реплику для чтения
    if not connection:
        return "Database connection failed", 500
    
    try:
        with connection.cursor() as cursor:
            # Получаем все задачи с информацией о пользователях
            sql = """
            SELECT t.*, u.username 
            FROM tasks t 
            LEFT JOIN users u ON t.user_id = u.id 
            ORDER BY t.created_at DESC
            """
            cursor.execute(sql)
            tasks = cursor.fetchall()
            
            # Получаем список пользователей для формы
            cursor.execute("SELECT id, username FROM users")
            users = cursor.fetchall()
            
        return render_template('index.html', tasks=tasks, users=users)
    except Exception as e:
        return f"Error: {e}", 500
    finally:
        connection.close()

@app.route('/add', methods=['POST'])
def add_task():
    """Добавление новой задачи"""
    title = request.form['title']
    description = request.form.get('description', '')
    user_id = request.form['user_id']
    priority = request.form.get('priority', 'medium')
    
    connection = get_db_connection(is_write=True)  # Используем мастер для записи
    if not connection:
        return "Database connection failed", 500
    
    try:
        with connection.cursor() as cursor:
            sql = """
            INSERT INTO tasks (title, description, user_id, priority, status, created_at, updated_at)
            VALUES (%s, %s, %s, %s, 'pending', %s, %s)
            """
            current_time = datetime.now()
            cursor.execute(sql, (title, description, user_id, priority, current_time, current_time))
        
        connection.commit()
        return redirect(url_for('index'))
    except Exception as e:
        connection.rollback()
        return f"Error adding task: {e}", 500
    finally:
        connection.close()

@app.route('/update/<int:task_id>', methods=['POST'])
def update_task(task_id):
    """Обновление статуса задачи"""
    new_status = request.form['status']
    
    connection = get_db_connection(is_write=True)  # Используем мастер для записи
    if not connection:
        return "Database connection failed", 500
    
    try:
        with connection.cursor() as cursor:
            sql = "UPDATE tasks SET status = %s, updated_at = %s WHERE id = %s"
            cursor.execute(sql, (new_status, datetime.now(), task_id))
        
        connection.commit()
        return redirect(url_for('index'))
    except Exception as e:
        connection.rollback()
        return f"Error updating task: {e}", 500
    finally:
        connection.close()

@app.route('/delete/<int:task_id>')
def delete_task(task_id):
    """Удаление задачи"""
    connection = get_db_connection(is_write=True)  # Используем мастер для записи
    if not connection:
        return "Database connection failed", 500
    
    try:
        with connection.cursor() as cursor:
            sql = "DELETE FROM tasks WHERE id = %s"
            cursor.execute(sql, (task_id,))
        
        connection.commit()
        return redirect(url_for('index'))
    except Exception as e:
        connection.rollback()
        return f"Error deleting task: {e}", 500
    finally:
        connection.close()

@app.route('/api/stats')
def get_stats():
    """API endpoint для получения статистики (использует реплику)"""
    connection = get_db_connection(is_write=False)  # Используем реплику для чтения
    if not connection:
        return jsonify({"error": "Database connection failed"}), 500
    
    try:
        with connection.cursor() as cursor:
            # Статистика по статусам
            cursor.execute("""
                SELECT status, COUNT(*) as count 
                FROM tasks 
                GROUP BY status
            """)
            status_stats = cursor.fetchall()
            
            # Статистика по приоритетам
            cursor.execute("""
                SELECT priority, COUNT(*) as count 
                FROM tasks 
                GROUP BY priority
            """)
            priority_stats = cursor.fetchall()
            
            # Статистика по пользователям
            cursor.execute("""
                SELECT u.username, COUNT(t.id) as task_count
                FROM users u
                LEFT JOIN tasks t ON u.id = t.user_id
                GROUP BY u.id, u.username
            """)
            user_stats = cursor.fetchall()
        
        return jsonify({
            "status_stats": status_stats,
            "priority_stats": priority_stats,
            "user_stats": user_stats
        })
    except Exception as e:
        return jsonify({"error": str(e)}), 500
    finally:
        connection.close()

@app.route('/health')
def health_check():
    """Health check endpoint для проверки подключений к БД"""
    master_conn = get_db_connection(is_write=True)
    replica_conn = get_db_connection(is_write=False)
    
    master_status = "OK" if master_conn else "FAILED"
    replica_status = "OK" if replica_conn else "FAILED"
    
    if master_conn:
        master_conn.close()
    if replica_conn:
        replica_conn.close()
    
    return jsonify({
        "master_connection": master_status,
        "replica_connection": replica_status,
        "timestamp": datetime.now().isoformat()
    })

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000, debug=True)
```

**templates/index.html** (шаблон главной страницы):
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Todo App - RDS + Read Replica</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 40px; }
        .container { max-width: 1200px; margin: 0 auto; }
        .task-form { background: #f5f5f5; padding: 20px; border-radius: 8px; margin-bottom: 30px; }
        .form-group { margin-bottom: 15px; }
        label { display: block; margin-bottom: 5px; font-weight: bold; }
        input, select, textarea { width: 100%; padding: 8px; border: 1px solid #ddd; border-radius: 4px; }
        button { background: #007bff; color: white; padding: 10px 20px; border: none; border-radius: 4px; cursor: pointer; }
        button:hover { background: #0056b3; }
        .task-list { margin-top: 30px; }
        .task-item { background: white; border: 1px solid #ddd; border-radius: 4px; padding: 15px; margin-bottom: 10px; }
        .task-header { display: flex; justify-content: space-between; align-items: center; }
        .task-title { font-weight: bold; font-size: 1.2em; }
        .task-priority { padding: 2px 8px; border-radius: 12px; font-size: 0.8em; }
        .priority-high { background: #ffcccc; }
        .priority-medium { background: #fff4cc; }
        .priority-low { background: #ccffcc; }
        .task-status { display: inline-block; padding: 4px 12px; border-radius: 12px; font-size: 0.9em; }
        .status-pending { background: #ffcccc; }
        .status-in_progress { background: #fff4cc; }
        .status-completed { background: #ccffcc; }
        .task-actions { margin-top: 10px; }
        .stats { background: #e9ecef; padding: 15px; border-radius: 8px; margin-bottom: 20px; }
    </style>
</head>
<body>
    <div class="container">
        <h1>📝 Todo App with RDS + Read Replica</h1>
        
        <div class="stats">
            <h3>📊 Database Connections</h3>
            <p><strong>Write Operations:</strong> RDS Master Instance</p>
            <p><strong>Read Operations:</strong> RDS Read Replica</p>
            <p><a href="/health">Check Database Health</a> | 
               <a href="/api/stats" target="_blank">View API Stats</a></p>
        </div>

        <!-- Форма добавления задачи -->
        <div class="task-form">
            <h2>➕ Add New Task</h2>
            <form action="/add" method="POST">
                <div class="form-group">
                    <label for="title">Title:</label>
                    <input type="text" id="title" name="title" required>
                </div>
                
                <div class="form-group">
                    <label for="description">Description:</label>
                    <textarea id="description" name="description" rows="3"></textarea>
                </div>
                
                <div class="form-group">
                    <label for="user_id">Assign to User:</label>
                    <select id="user_id" name="user_id" required>
                        <option value="">Select User</option>
                        {% for user in users %}
                        <option value="{{ user.id }}">{{ user.username }}</option>
                        {% endfor %}
                    </select>
                </div>
                
                <div class="form-group">
                    <label for="priority">Priority:</label>
                    <select id="priority" name="priority">
                        <option value="low">Low</option>
                        <option value="medium" selected>Medium</option>
                        <option value="high">High</option>
                    </select>
                </div>
                
                <button type="submit">Add Task</button>
            </form>
        </div>

        <!-- Список задач -->
        <div class="task-list">
            <h2>📋 Task List (Read from Replica)</h2>
            
            {% if tasks %}
                {% for task in tasks %}
                <div class="task-item">
                    <div class="task-header">
                        <span class="task-title">{{ task.title }}</span>
                        <span class="task-priority priority-{{ task.priority }}">
                            {{ task.priority|upper }}
                        </span>
                    </div>
                    
                    {% if task.description %}
                    <p>{{ task.description }}</p>
                    {% endif %}
                    
                    <div>
                        <strong>Assigned to:</strong> {{ task.username }}
                        | <strong>Created:</strong> {{ task.created_at.strftime('%Y-%m-%d %H:%M') }}
                        {% if task.updated_at != task.created_at %}
                        | <strong>Updated:</strong> {{ task.updated_at.strftime('%Y-%m-%d %H:%M') }}
                        {% endif %}
                    </div>
                    
                    <div class="task-actions">
                        <form action="/update/{{ task.id }}" method="POST" style="display: inline;">
                            <select name="status" onchange="this.form.submit()">
                                <option value="pending" {% if task.status == 'pending' %}selected{% endif %}>Pending</option>
                                <option value="in_progress" {% if task.status == 'in_progress' %}selected{% endif %}>In Progress</option>
                                <option value="completed" {% if task.status == 'completed' %}selected{% endif %}>Completed</option>
                            </select>
                            <span class="task-status status-{{ task.status }}">
                                {{ task.status|replace('_', ' ')|title }}
                            </span>
                        </form>
                        
                        <a href="/delete/{{ task.id }}" 
                           onclick="return confirm('Are you sure you want to delete this task?')"
                           style="color: red; margin-left: 15px;">🗑️ Delete</a>
                    </div>
                </div>
                {% endfor %}
            {% else %}
                <p>No tasks found. Create your first task above!</p>
            {% endif %}
        </div>
    </div>
</body>
</html>
```

#### 5. Запуск приложения

```bash
# В папке todo-app
cd ~/todo-app

# Сделаем файл исполняемым
chmod +x app.py

# Запустим приложение
python3 app.py
```

![](screenshots/15.png)

#### 6. Настройка безопасности

Добавим правило в Security Group для доступа к приложению:

```bash
# Добавим правило для порта 5000 в web-security-group
# Source: 0.0.0.0/0 или наш IP для безопасности
```

#### 7. Проверка работы

Откроем в браузере: `http://3.65.227.27:5000`

![](screenshots/16.png)

#### 8. Демонстрация разделения чтения/записи

**Для проверки работы read replica:**

1. **Чтение данных** (использует реплику):
   - Главная страница (`/`)
   - API статистики (`/api/stats`)
   - Health check (`/health`)

2. **Запись данных** (использует мастер):
   - Добавление задачи (`/add`)
   - Обновление статуса (`/update/<id>`)
   - Удаление задачи (`/delete/<id>`)

#### 9. Проверка функциональности

1. ✅ **CREATE** - Добавление новых задач
2. ✅ **READ** - Просмотр списка задач (с реплики)
3. ✅ **UPDATE** - Изменение статуса задач
4. ✅ **DELETE** - Удаление задач
5. ✅ **Разделение БД** - Запись на мастер, чтение с реплики

Приложение успешно демонстрирует работу с Amazon RDS, использование Read Replicas для масштабирования read-нагрузки и выполнение всех CRUD операций.

## Список использованных источников

1. AWS Documentation - Amazon RDS User Guide
2. MySQL 8.0 Reference Manual
3. AWS CLI Command Reference
4. Flask AWS SDK Documentation

## Вывод

В ходе лабораторной работы успешно освоены ключевые аспекты работы с облачными базами данных AWS. Получены практические навыки создания и настройки реляционной БД в Amazon RDS, включая работу с Read Replicas для масштабирования read-нагрузки. Освоены принципы подключения приложений к облачным БД и выполнения CRUD операций.

**Рекомендации по безопасности:**
- Использование AWS Secrets Manager для хранения учетных данных БД
- Регулярное вращение паролей
- Мониторинг и алертинг на подозрительную активность
- Регулярное создание снапшотов БД