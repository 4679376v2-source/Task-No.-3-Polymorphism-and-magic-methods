some_reviewer = Reviewer('Some', 'Buddy')
print(some_reviewer)
# Имя: Some
# Фамилия: Buddy

some_lecturer = Lecturer('Some', 'Buddy')
some_lecturer.courses_attached += ['Python']
student = Student('Ruoy', 'Eman', 'М')
student.courses_in_progress += ['Python', 'Git']
student.finished_courses += ['Введение в программирование']
student.rate_lecture(some_lecturer, 'Python', 9.9)
print(some_lecturer)
# Имя: Some
# Фамилия: Buddy
# Средняя оценка за лекции: 9.9

some_reviewer.courses_attached += ['Python']
some_reviewer.rate_hw(student, 'Python', 9.9)
print(student)
# Имя: Ruoy
# Фамилия: Eman
# Средняя оценка за домашние задания: 9.9
# Курсы в процессе изучения: Python, Git
# Завершенные курсы: Введение в программирование