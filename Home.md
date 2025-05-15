[Техническое задание.docx](https://github.com/user-attachments/files/20208786/default.docx)

[Спецификация.docx](https://github.com/user-attachments/files/20208788/default.docx)

Функциональные требования приложения:
- возможность записываться на практические занятия;
- осуществление просмотра расписания теоретических занятий;
- просмотр информации об инструкторах, осуществляющих практическое занятие;
- возможность добавления свободных окон в расписание.   

Нефункциональные требования:
- интуитивно понятный интерфейс;
- быстрый и легкий просмотр расписания;
- ограничение размера приложения до 100 Мбайт на жестком диске и потребления не более 128 Мбайт оперативной памяти.

Диаграмма вариантов использования
![диаграмма вариантов использования](https://github.com/user-attachments/assets/1aa873bb-5644-48ff-8f2c-59d1713012ba)

Диаграмма детализации
![диаграмма детализация](https://github.com/user-attachments/assets/b37c5c99-6f13-4544-9227-a48680062a1f)

Диаграмма деятельности
![диаграмма деятельности](https://github.com/user-attachments/assets/f421402f-35eb-4583-a5c5-7d5479ebf152)

Диаграмма компонентов без БД
![диаграмма компонентов без бд](https://github.com/user-attachments/assets/0a2eb16a-24a7-4951-9187-2c704b433e2b)

Диаграмма компонентов с БД
![диаграмма компонентов с бд](https://github.com/user-attachments/assets/bd7fedbf-2906-4883-8be9-a9a721e93394)

Диаграмма последовательностей
![диаграмма посл](https://github.com/user-attachments/assets/7f49283a-4cba-4663-84ac-813c67066cd1)

Диаграмма потоков
![диаграмма потоков](https://github.com/user-attachments/assets/3d94bfdf-57f4-40eb-9ff2-653e84beee7b)

Диаграмма развертывания
![диаграмма развертывания](https://github.com/user-attachments/assets/0532b179-7ad1-4af0-8362-0d89142691a3)

Диаграмма состояния
![диаграмма состояния](https://github.com/user-attachments/assets/ca4249d7-1fbe-46fc-9d9b-5b2c04feca27)


Макеты приложения

![image](https://github.com/user-attachments/assets/047f4ff1-2aed-4526-aa31-4611acfb13be)

![image](https://github.com/user-attachments/assets/885b43bc-f61d-4810-ba04-177839c04047)

![image](https://github.com/user-attachments/assets/2beec715-5225-40ef-8984-a400e8c86329)

![image](https://github.com/user-attachments/assets/69cfc9fe-46d8-40d2-ae43-9084f2a21fc5)

![image](https://github.com/user-attachments/assets/818e2035-b58f-439b-ad4b-2d2d86ee8e36)

Код приложения

namespace CourseWork
{
    public class BD
    {
        string connectString = "Host=localhost;Username=postgres;Password=1234;Database=Professional";

        NpgsqlConnection connect;

        string query;

        public User user;

        public StudentClass student;

        public InstructorsClass instructor;

        public BD()
        {
            try
            {
                connect = new NpgsqlConnection(connectString);
                connect.Open();
                Console.WriteLine("Подключение к базе данных открыто");
            }
            catch (Exception ex)
            {
                Console.WriteLine("При подключение к базе данных ввозникла ошибка: {ex.Message}");
            }
            finally
            {
                Console.Read();
            }
        }

        public bool IsStudent(User user, int id_user)
        {
            query = "SELECT * FROM students WHERE id_user = @id";

            using (var cmd = new NpgsqlCommand(query, connect))
            {
                cmd.Parameters.AddWithValue("id", id_user);


                using (var reader = cmd.ExecuteReader())
                {
                    if (reader.Read())
                    {
                        // Извлекаем данные из результата запроса и создаем объект User
                        int id_student = reader.GetInt32(reader.GetOrdinal("id_student"));
                        string category = reader.GetString(reader.GetOrdinal("category"));
                        string name_group = reader.GetString(reader.GetOrdinal("name_group"));

                        student = new StudentClass(user, id_student, category, name_group);
                        return true;
                    }
                    else
                    {
                        return false;
                    }
                }
            }
        }

        public List<InfStudent> GetStudentInfo() // More descriptive name
        {
            List<InfStudent> students = new List<InfStudent>();

            query = @"
                    SELECT * FROM lessons l
                    INNER JOIN students s ON l.id_student = s.id_student
                    INNER JOIN users u ON s.id_user = u.id_user;
                    ";
            using (var command = new NpgsqlCommand(query, connect))
            {
                using (var reader = command.ExecuteReader())
                {
                    while (reader.Read())
                    {
                        int id_user = reader.GetInt32(reader.GetOrdinal("id_user"));
                        string login = reader.GetString(reader.GetOrdinal("login"));
                        string password = reader.GetString(reader.GetOrdinal("pass"));
                        string name = reader.GetString(reader.GetOrdinal("nam"));
                        string surname = reader.GetString(reader.GetOrdinal("surname"));
                        string patronymic = reader.GetString(reader.GetOrdinal("patronymic"));
                        string phone_number = reader.GetString(reader.GetOrdinal("phone_number"));
                        string date_birth = reader.GetString(reader.GetOrdinal("date_birth"));

                        int id_student = reader.GetInt32(reader.GetOrdinal("id_student"));
                        string category = reader.GetString(reader.GetOrdinal("category"));
                        string name_group = reader.GetString(reader.GetOrdinal("name_group"));

                        StudentClass student = new StudentClass(new User(id_user, login, password, name, surname, patronymic, phone_number, date_birth), id_student, category, name_group);

                        int id_lesson = reader.GetInt32(reader.GetOrdinal("id_lesson"));
                        int id_instructor = reader.GetInt32(reader.GetOrdinal("id_instructor"));
                        string date = reader.GetString(reader.GetOrdinal("date"));
                        string time = reader.GetString(reader.GetOrdinal("lesson_time"));


                        students.Add(new InfStudent(student, new Lesson(id_lesson, id_instructor, date, time, id_student)));
                    }
                }
            }
            return students;
        }


        public List<Lesson> AllLessonFree(int id_instructor)
        {
            List<Lesson> lessons = new List<Lesson>();

            query = "SELECT * FROM lessons WHERE id_instructor = @instructorId AND id_student IS NULL";
            using (var command = new NpgsqlCommand(query, connect))
            {
                command.Parameters.AddWithValue("@instructorId", id_instructor);

                using (var reader = command.ExecuteReader())
                {
                    while (reader.Read())
                    {
                        int id_lesson = reader.GetInt32(reader.GetOrdinal("id_lesson"));
                        int id_instruct = reader.GetInt32(reader.GetOrdinal("id_instructor"));
                        string date = reader.GetString(reader.GetOrdinal("date"));
                        string time = reader.GetString(reader.GetOrdinal("lesson_time"));
                        int id_student = 0;

                        Lesson lesson = new Lesson(id_lesson, id_instruct, date, time, id_student);

                        lessons.Add(lesson);
                    }
                    return lessons;
                }
            }
        }

        public bool UpdateLesson(int id_lesson, int id_student)
        {
            try
            {
                query = "UPDATE lessons SET id_student = @studentId WHERE id_lesson = @lessonId";

                using (var command = new NpgsqlCommand(query, connect))
                {
                    command.Parameters.AddWithValue("@studentId", id_student);
                    command.Parameters.AddWithValue("@lessonId", id_lesson);

                    int rowsAffected = command.ExecuteNonQuery();

                    return rowsAffected == 1;
                }
            }
            catch (Exception ex)
            {
                Console.WriteLine($"Ошибка при изменении урока: {ex.Message}");
                return false;
            }
        }

        public bool IsInstructors(User user, int id_user)
        {
            query = "SELECT * FROM instructors WHERE id_user = @id";

            using (var cmd = new NpgsqlCommand(query, connect))
            {
                cmd.Parameters.AddWithValue("id", id_user);


                using (var reader = cmd.ExecuteReader())
                {
                    if (reader.Read())
                    {
                        // Извлекаем данные из результата запроса и создаем объект User
                        int id_instructor = reader.GetInt32(reader.GetOrdinal("id_instructor"));
                        string experience = reader.GetString(reader.GetOrdinal("experience"));
                        string car = reader.GetString(reader.GetOrdinal("car"));
                        string car_number = reader.GetString(reader.GetOrdinal("car_number"));

                        instructor = new InstructorsClass(user, id_instructor, experience, car, car_number);
                        return true;
                    }
                    else
                    {
                        return false;
                    }
                }
            }
        }

        public bool CreateLess(int id_instructor, string date, string time)
        {
            try
            {
                query = "INSERT INTO lessons(id_instructor, date, lesson_time) VALUES (@id_instructor, @date, @time)";

                using (var cmd = new NpgsqlCommand(query, connect))
                {
                    cmd.Parameters.AddWithValue("@id_instructor", id_instructor);
                    cmd.Parameters.AddWithValue("@date", date);
                    cmd.Parameters.AddWithValue("@time", time);

                    int answer = cmd.ExecuteNonQuery();
                    return answer > 0;
                }
            }
            catch (Exception ex)
            {
                Console.WriteLine($"Ошибка при добавлении урока: {ex.Message}");
                return false;
            }

        }

        public List<InstructorsClass> AllInstructors()
        {
            List<InstructorsClass> instructorsList = new List<InstructorsClass>();

            query = "SELECT * FROM instructors i INNER JOIN users u ON i.id_user = u.id_user";

            using (var cmd = new NpgsqlCommand(query, connect))
            {
                using (var reader = cmd.ExecuteReader())
                {
                    while (reader.Read())
                    {
                        // Извлекаем данные из результата запроса и создаем объект User
                        int id_user = reader.GetInt32(reader.GetOrdinal("id_user"));
                        string loginDb = reader.GetString(reader.GetOrdinal("login"));
                        string passwordDb = reader.GetString(reader.GetOrdinal("pass"));
                        string name = reader.GetString(reader.GetOrdinal("nam"));
                        string surname = reader.GetString(reader.GetOrdinal("surname"));
                        string patronymic = reader.GetString(reader.GetOrdinal("patronymic"));
                        string phone_number = reader.GetString(reader.GetOrdinal("phone_number"));
                        string date_birth = reader.GetString(reader.GetOrdinal("date_birth"));
                        int id_instructor = reader.GetInt32(reader.GetOrdinal("id_instructor"));
                        string experience = reader.GetString(reader.GetOrdinal("experience"));
                        string car = reader.GetString(reader.GetOrdinal("car"));
                        string car_number = reader.GetString(reader.GetOrdinal("car_number"));

                        User userdop = new User(id_user, loginDb, passwordDb, name, surname, patronymic, phone_number, date_birth);
                        InstructorsClass instructordop = new InstructorsClass(userdop, id_instructor, experience, car, car_number);

                        instructorsList.Add(instructordop);
                    }
                    return instructorsList;
                }
            }
        }




        public int IsUserBD(string login, string password)
        {
            query = "SELECT * FROM users WHERE login = @login AND pass = @password";


            using (var cmd = new NpgsqlCommand(query, connect))
            {

                cmd.Parameters.AddWithValue("login", login.Trim());
                cmd.Parameters.AddWithValue("password", password.Trim());

                try
                {
                    using (var reader = cmd.ExecuteReader())
                    {
                        if (reader.Read())
                        {
                            // Извлекаем данные из результата запроса и создаем объект User
                            int id_user = reader.GetInt32(reader.GetOrdinal("id_user"));
                            string loginDb = reader.GetString(reader.GetOrdinal("login"));
                            string passwordDb = reader.GetString(reader.GetOrdinal("pass"));
                            string name = reader.GetString(reader.GetOrdinal("nam"));
                            string surname = reader.GetString(reader.GetOrdinal("surname"));
                            string patronymic = reader.GetString(reader.GetOrdinal("patronymic"));
                            string phone_number = reader.GetString(reader.GetOrdinal("phone_number"));
                            string date_birth = reader.GetString(reader.GetOrdinal("date_birth"));

                            user = new User(id_user, loginDb, passwordDb, name, surname, patronymic, phone_number, date_birth);
                            // Создаем и возвращаем объект User
                            //user = new User(id_user, loginDb, passwordDb, name, surname, patronymic, phone_number, date_birth);
                        }
                        else
                        {
                            // Если пользователь не найден, возвращаем null
                            return 0;
                        }
                    }
                }
                catch (Exception ex)
                {
                    // Логируем ошибку и возвращаем null при возникновении исключения
                    Console.WriteLine(ex.Message);
                    return 0;
                }
            }
            if (IsStudent(user, user.id_user))
            {
                return 1;
            }
            else if (IsInstructors(user, user.id_user))
            {
                return 2;
            }
            else { return 0; }
        }
    }
}

Тестовый граф, тестовые пути и результаты тест‐кейсов

![image](https://github.com/user-attachments/assets/4753579f-5fae-4931-8ef0-c8c2835b193c)

1.Открытие программы;  
2.Окно авторизации;  
3.Окно личного кабинета студента;  
4.Окно личного кабинета инструктора;  
5.Окно записи на вождение;  
6.Окно Утвержденных записей;  
7.Закрытие программы;  
Тестовые пути для данного графа для пользователя:  
–Т1: 1-2-7;  
–Т2: 1-2-3-7;  
–Т3: 1-2-3-5-7;  
–Т4: 1-2-4-7;  
–Т5: 1-2-4-6-7;  
Путь 1: окно авторизации, закрытие программы.      
Путь 2: окно авторизации, окно личного кабинета студента, закрытие программы.      
Путь 3: окно авторизации, окно личного кабинета студента, окно записи на вождение, закрытие программы.     
Путь 4: окно авторизации, окно личного кабинета студента, окно личного кабинета инструктора, закрытие программы.       
Путь 5: окно авторизации, окно личного кабинета инструктора, окно утвержденных записей, закрытие программы.         
![image](https://github.com/user-attachments/assets/9798f7b1-53f4-4752-ab30-c73082887a90)
![image](https://github.com/user-attachments/assets/76666527-e8e1-493d-bc03-c5454fd5cafa)


Руководство пользователя.
1. Введение.   
Данное программное обеспечение создано в целях учебной практики. Разработка приложения "Система учёта деятельности автошколы «Профессионал»" Пользователь должен обладать опытом работы с ОС Windows, навыки работы с программами подобного типа. В перечень эксплуатационной документации относится: ТЗ.

2. Назначение и условие применения.   
С помощью данного программного обеспечения можно просматривать данные, вести отчет по оказанным услугам автошколы. Работа с приложением возможна при условии, что ваша операционная система является Windows 7 или выше.  


3. Подготовка к работе.   
Для работы с программным продуктом необходимо следующее программное обеспечение:  
-Microsoft Visual Studio Community 2022 Перед началом работы с приложением на рабочем месте пользователя необходимо выполнить следующие действия:  
-Открыть программу Microsoft Visual Studio Community 2022.  
-Найти программу “CourseWork”.  
-Открыть ее. Нажать на кнопку «Пуск» (рис. 1)  

![image](https://github.com/user-attachments/assets/c97eed2d-a1a2-4a11-a5d7-9254411550d8)  

4. Описание операций Программный продукт выполняет функции и задачи, приведенные в таблице ниже:


![image](https://github.com/user-attachments/assets/d34dab61-e83f-4ec1-bcd2-87f803349863)


Ниже приведено описание пользовательских операций для выполнения каждой из задач.
Рисунок 1 – кнопка «Пуск».  
Для проверки доступности программного продукта ничего не нужно делать.  

5. Ниже приведено описание пользовательских операций для выполнения каждой из задач.

Основные действия в требуемой последовательности:
1. Ввод логина и пароля для авторизации.(рис.2)


![image](https://github.com/user-attachments/assets/2a2aeb31-cd46-4843-9ec0-de3a405323c8)  
Рисунок 2 - окно авторизации

Результат операции - вход в личный кабинет.(рис.3)

![image](https://github.com/user-attachments/assets/cb687e2b-61b0-4697-8faf-85816f9b437a)  
Рисунок 3 - личный кабинет студента

Таким же образом авторизуется инструктор (рис.4)

![image](https://github.com/user-attachments/assets/5491be45-972a-4df7-adeb-670ac158f262)  
Рисунок 4 - личный кабинет инструктора.

2. Запись на вождение.(рис.5)

![image](https://github.com/user-attachments/assets/bc163cac-cb0b-49fa-b456-2017ddd112a4)  
Рисунок 5 - окно записи на вождение.

Результат операции - запись на вождение (рис.6)

![image](https://github.com/user-attachments/assets/7c1521f4-4f59-4d23-b18b-bd2cf856deea)  
Рисунок 6 - создание записи.



