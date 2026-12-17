int dayNumber = 6;

switch (dayNumber) 
{
    case 5 or 6 or 7: 
        Console.WriteLine("Выходной"); 
        break;
    default: 
        Console.WriteLine("Будний"); 
        break;
}


// Шаг 2. Диапазоны через and
int score = 78;

switch (score) 
{
    case >= 0 and <= 39:
        Console.WriteLine("Неудовлетворительно");
        break;
    case >= 40 and <= 59:
        Console.WriteLine("Удовлетворительно");
        break;
    case >= 60 and <= 79:
        Console.WriteLine("Хорошо");
        break;
    case >= 80 and <= 100:
        Console.WriteLine("Отлично");
        break;
    default:
        Console.WriteLine("Некорректный балл");
        break;
}

// Задание с температурой (switch expression)
int temperature = 20;

string result = temperature switch {
    < 0 => "Мороз",
    >= 0 and <= 14 => "Прохладно",
    >= 15 and <= 24 => "Комфортно",
    >= 25 and <= 34 => "Жарко",
    >= 35 => "Очень жарко"
};

Console.WriteLine(result);

// Задание с ролями (switch expression)
string role = "user";

string result = role switch {
    "admin" => "Полный доступ",
    "teacher" => "Доступ преподавателя",
    _ => "Ограниченный доступ"
};

Console.WriteLine(result);


// Задание с ключевым словом when
int age = 20;
bool hasTicket = true;

switch (age) {
    case >= 18 when hasTicket:
        Console.WriteLine("Вход разрешён");
        break;
    case >= 18:
        Console.WriteLine("Нет билета");
        break;
    default:
        Console.WriteLine("Возраст не подходит");
        break;
}

int month = 12;

string season = month switch {
    12 or 1 or 2 => "Зима",
    3 or 4 or 5 => "Весна",
    6 or 7 or 8 => "Лето",
    9 or 10 or 11 => "Осень",
    _ => "Неверный месяц"
};

Console.WriteLine(season);

int age = 25;

string ageCategory = age switch {
    < 0 => "Ошибка",
    >= 0 and <= 6 => "Ребёнок",
    >= 7 and <= 17 => "Подросток",
    >= 18 and <= 64 => "Взрослый",
    >= 65 => "Пенсионер"
};

Console.WriteLine(ageCategory);

string userRole = "admin";

string accessLevel = userRole switch {
    "admin" => "Полный доступ",
    "teacher" => "Доступ преподавателя",
    "user" => "Ограниченный доступ",
    _ => "Неизвестная роль"
};

Console.WriteLine(accessLevel);

int hour = 14;

string tariff = hour switch {
    >= 0 and <= 5 => "Ночной тариф",
    >= 6 and <= 9 => "Утренний тариф",
    >= 10 and <= 17 => "Дневной тариф",
    >= 18 and <= 23 => "Вечерний тариф",
    _ => "Некорректный час"
};

Console.WriteLine(tariff);

int number = 42;

string numberCategory = number switch {
    < 0 => "Отрицательное",
    1 or 2 or 3 => "Маленькое число",
    >= 0 and <= 9 => "Однозначное",
    >= 10 and <= 99 => "Двузначное",
    >= 100 => "Трёхзначное или больше"
};

Console.WriteLine(numberCategory);









int totalExercises = 8;

for (int number = totalExercises; number >= 1; number--) 
{
    Console.WriteLine($"Упражнение {number}");
}

Console.WriteLine("Домашнее задание готово");

------
for (int room = 5; room <= 50; room += 5) 
{
    Console.WriteLine($"Кабинет {room}");
}

------

int totalWeeks = 3;

for (int week = 1; week <= totalWeeks; week++) 
{
    for (int day = 1; day <= 5; day++) 
    {
        Console.WriteLine($"Неделя {week}, день {day}");
    }
    Console.WriteLine("^_^");
}
------

int skippedTickets = 0;

for (int ticket = 1; ticket <= 30; ticket++) 
{
    if (ticket == 4 || ticket == 12 || ticket == 19) 
    {
        skippedTickets++;
        continue;
    }

    Console.WriteLine($"Первый доступный билет: {ticket}");
    Console.WriteLine($"Пропущено билетов: {skippedTickets}");
    break;
}

------

int n = 15;

for (int i = 1; i <= n; i += 2)
{
    Console.WriteLine(i);
}


for (int i = 100; i >= 0; i -= 10)
{
    Console.WriteLine(i);
}

for (int i = 1; i <= 9; i++)
{
    for (int j = 1; j <= 9; j++)
    {
        Console.WriteLine($"{i} * {j} = {i * j}");
    }
    Console.WriteLine(); // Разделитель между блоками чисел
}

for (int i = 1; i <= 50; i++)
{
    if (i % 7 == 0)
    {
        Console.WriteLine($"Первое число, кратное 7: {i}");
        break;
    }

    if (i % 3 == 0)
    {
        continue;
    }

    Console.WriteLine(i);
}

------

int n = 22;
int sum = 0;

for (int i = 1; i <= n; i++)
{
    if (i % 5 == 0)
    {
        continue;
    }
    sum += i;
}

Console.WriteLine($"Сумма чисел от 1 до {n} без кратных 5 равна: {sum}");


------

Console.Write("Введите общее количество недель тренировок N: ");
int n = int.Parse(Console.ReadLine());

int trainingDaysCount = 0;
bool enough = false;

for (int week = 1; week <= n && !enough; week++)
{
    for (int day = 1; day <= 7; day++)
    {
        if (day == 7)
        {
            continue;
        }

        trainingDaysCount++;

        if (trainingDaysCount == 20)
        {
            enough = true;
            Console.WriteLine($"Набрано 20 тренировочных дней! Остановка на неделе {week}, день {day}.");
            break;
        }
    }
}



10.

string subject = "Программирование";

foreach (char letter in subject) 
{
    Console.WriteLine(letter);
}

Console.WriteLine($"Общее количество букв: {subject.Length}");

------

int[] grades = { 4, 5, 3, 5, 4 };
int sum = 0;

foreach (int grade in grades) 
{
    Console.WriteLine(grade);
    sum += grade;
}

double average = (double)sum / grades.Length;
Console.WriteLine($"Средний балл: {average}");

------

string[] students = { "Аня", "Ярослав", "Вика" };
int studentCount = 0;

foreach (string student in students) 
{
    Console.WriteLine(student);
    studentCount++;
}

Console.WriteLine($"Всего учеников: {studentCount}");

------
int[] points = { 10, 20, 15 };

for (int i = 0; i < points.Length; i++)
{
    points[i] = points[i] + 5;
}

for (int i = 0; i < points.Length; i++)
{
    Console.WriteLine(points[i]);
}


------

int[] numbers = { 10, 23, 5, 42, 17 };
int sum = 0;

foreach (int num in numbers)
{
    Console.WriteLine(num);
    sum += num;
}

Console.WriteLine($"Сумма: {sum}");


string[] days = { "Понедельник", "Вторник", "Среда", "Четверг", "Пятница", "Суббота", "Воскресенье" };

foreach (string day in days)
{
    Console.WriteLine($"{day}!");
}


string word = "программирование";
int vowelsCount = 0;

foreach (char letter in word)
{
    if (letter is 'а' or 'е' or 'ё' or 'и' or 'о' or 'у' or 'ы' or 'э' or 'ю' or 'я')
    {
        vowelsCount++;
    }
}

Console.WriteLine($"Количество гласных букв: {vowelsCount}");


int[] grades = { 4, 3, 5, 2, 5, 4 };
int maxGrade = int.MinValue;

foreach (int grade in grades)
{
    if (grade > maxGrade)
    {
        maxGrade = grade;
    }
}

Console.WriteLine($"Наибольшая оценка: {maxGrade}");

------

int[] numbers = { 4, 8, 15, 16, 23, 42 };

for (int i = 0; i < numbers.Length; i++)
{
    numbers[i] = numbers[i] + 1;
}

foreach (int num in numbers)
{
    Console.WriteLine(num);
}


------
string[] names = { "Аня", "Борис", "Вика", "Дима" };
int[] grades = { 5, 4, 5, 3 };

int sum = 0;
int maxGrade = int.MinValue;
string bestStudent = "";

for (int i = 0; i < names.Length; i++)
{
    Console.WriteLine($"{names[i]} — {grades[i]}");
    
    sum += grades[i];

    if (grades[i] > maxGrade)
    {
        maxGrade = grades[i];
        bestStudent = names[i];
    }
}

double average = (double)sum / grades.Length;

Console.WriteLine($"Средний балл по классу: {average}");
Console.WriteLine($"Ученик с максимальной оценкой: {bestStudent}");


------

11.

PrintHeader();
PrintHeader();
Console.WriteLine("Основная часть программы");
PrintFooter();

void PrintHeader() {
    Console.WriteLine("^__^");
    Console.WriteLine("Лабораторная работа №13");
    Console.WriteLine("Дата формирования отчёта");
    Console.WriteLine("0_0");
}

void PrintFooter() {
    Console.WriteLine(">_<");
    Console.WriteLine("      Конец программы");
    Console.WriteLine("X_X");
}

------
void PrintStudentCard(string name, int age, string groupNumber) {
    Console.WriteLine($"Студент: {name}, возраст: {age}, группа: {groupNumber}");
}

PrintStudentCard("Егор", 18, "ИСП-21");
PrintStudentCard("Валерия", 17, "ИСП-22");
------
double CalculateScholarship(double baseAmount, double bonusPercent) {
    return baseAmount + baseAmount * bonusPercent / 100;
}

bool IsEligibleForBonus(double averageGrade) {
    return averageGrade >= 4.5;
}

double currentAverageGrade = 4.7;
double baseScholarship = 2000;
double finalResult;

if (IsEligibleForBonus(currentAverageGrade)) {
    finalResult = CalculateScholarship(baseScholarship, 15);
} else {
    finalResult = CalculateScholarship(baseScholarship, 0);
}

Console.WriteLine(finalResult);
------
double CalculateAverageGrade(int[] grades) {
    int sum = 0;
    foreach (int grade in grades) {
        sum += grade;
    }
    return (double)sum / grades.Length;
}

int CountFives(int[] grades) {
    int count = 0;
    foreach (int grade in grades) {
        if (grade == 5) {
            count++;
        }
    }
    return count;
}

int[] gradesArray = { 4, 5, 3, 5, 4 };
double average = CalculateAverageGrade(gradesArray);
int fives = CountFives(gradesArray);

Console.WriteLine($"Средний балл: {average}");
Console.WriteLine($"Количество пятёрок: {fives}");
------
void PrintDivider() {
    Console.WriteLine("--------------------------------");
}

Console.WriteLine("Текст до первого разделителя");
PrintDivider();
Console.WriteLine("Текст между разделителями");
PrintDivider();
Console.WriteLine("Текст в самом конце");
------
void PrintPerson(string name, int age) {
    Console.WriteLine($"Имя: {name}, Возраст: {age} лет");
}

PrintPerson("Иван", 20);
PrintPerson("Анна", 19);
PrintPerson("Сергей", 25);
------
bool IsEven(int number) {
    return number % 2 == 0;
}

int testNumber = 14;

if (IsEven(testNumber)) {
    Console.WriteLine($"Число {testNumber} является чётным");
} else {
    Console.WriteLine($"Число {testNumber} является нечётным");
}

------
int FindMax(int[] numbers) {
    int max = numbers[0];
    foreach (int num in numbers) {
        if (num > max) {
            max = num;
        }
    }
    return max;
}

int[] array = { 4, 12, 8, 23, 5 };
int maxResult = FindMax(array);
Console.WriteLine($"Максимальное число в массиве: {maxResult}");
------
bool ContainsValue(int[] numbers, int target) {
    foreach (int num in numbers) {
        if (num == target) {
            return true;
        }
    }
    return false;
}

int[] myNumbers = { 5, 10, 15, 20, 25 };
int searchTarget = 15;

if (ContainsValue(myNumbers, searchTarget)) {
    Console.WriteLine($"Значение {searchTarget} найдено в массиве");
} else {
    Console.WriteLine($"Значение {searchTarget} не найдено в массиве");
}
------
13.

int[] recordBooks = { 1042, 1058, 1071, 1093, 1105 };
int target = 9999;
bool found = false;

foreach (int number in recordBooks) {
    if (number == target) {
        found = true;
        break;
    }
}

Console.WriteLine(found ? "Студент найден" : "Студент не найден");
------
int variant = 1;
bool isPrime = true;

if (variant <= 1) {
    Console.WriteLine("Единица и отрицательные числа не являются ни простыми, ни составными");
} else {
    for (int divisor = 2; divisor < variant; divisor++) {
        if (variant % divisor == 0) {
            isPrime = false;
            break;
        }
    }
    Console.WriteLine(isPrime ? "Номер варианта простой" : "Номер варианта составной");
}
------
int[] pointsPerLab = { 8, -1, 10, 9, -1, 7 };
int sum = 0;
int passedLabsCount = 0;

foreach (int points in pointsPerLab) {
    if (points < 0) {
        continue;
    }
    sum += points;
    passedLabsCount++;
}

Console.WriteLine($"Сумма баллов за сданные работы: {sum}");
Console.WriteLine($"Количество сданных работ: {passedLabsCount}");
------
int[] groupIds = { 101, 104, 107, 104, 110 };
bool hasDuplicates = false;

for (int i = 0; i < groupIds.Length; i++) {
    for (int j = i + 1; j < groupIds.Length; j++) {
        if (groupIds[i] == groupIds[j]) {
            hasDuplicates = true;
            Console.WriteLine($"Найдена пара дубликатов: {groupIds[i]} и {groupIds[j]}");
            break;
        }
    }
    if (hasDuplicates) {
        break;
    }
}

Console.WriteLine(hasDuplicates ? "Есть повторяющиеся номера" : "Все номера уникальны");
------
int[] numbers = { 10, 20, 30, 40, 50 };
int target = 30;
int index = -1;
bool found = false;

for (int i = 0; i < numbers.Length; i++)
{
    if (numbers[i] == target)
    {
        index = i;
        found = true;
        break;
    }
}

if (found)
{
    Console.WriteLine($"Индекс числа: {index}");
}
else
{
    Console.WriteLine("Числа нет в массиве");
}
------
int number = 29;
bool isPrime = true;

if (number <= 1)
{
    isPrime = false;
}
else
{
    for (int i = 2; i < number; i++)
    {
        if (number % i == 0)
        {
            isPrime = false;
            break;
        }
    }
}

Console.WriteLine(isPrime ? "Число простое" : "Число не простое");
------
int[] numbers = { 4, 7, 2, 9, 8, 5 };
int sum = 0;

foreach (int num in numbers)
{
    if (num % 2 != 0)
    {
        continue;
    }
    sum += num;
}

Console.WriteLine($"Сумма чётных чисел: {sum}");
------
int[] numbers = { 5, 12, 8, 12, 3 };
bool hasDuplicates = false;

for (int i = 0; i < numbers.Length; i++)
{
    for (int j = i + 1; j < numbers.Length; j++)
    {
        if (numbers[i] == numbers[j])
        {
            hasDuplicates = true;
            break;
        }
    }
    if (hasDuplicates)
    {
        break;
    }
}

Console.WriteLine(hasDuplicates ? "Есть повторяющиеся элементы" : "Все элементы уникальны");
------
string word = "довод";
bool isPalindrome = true;

for (int i = 0; i < word.Length / 2; i++)
{
    if (word[i] != word[word.Length - 1 - i])
    {
        isPalindrome = false;
        break;
    }
}

Console.WriteLine(isPalindrome ? "Слово является палиндромом" : "Слово не является палиндромом");
------
int[] numbers = { 2, 7, 11, 15, 3 };
int target = 10;
bool found = false;

for (int i = 0; i < numbers.Length; i++)
{
    for (int j = i + 1; j < numbers.Length; j++)
    {
        if (numbers[i] + numbers[j] == target)
        {
            Console.WriteLine($"Пара найдена: индексы {i} и {j}");
            found = true;
            break;
        }
    }
    if (found)
    {
        break;
    }
}

if (!found)
{
    Console.WriteLine("Пара не найдена");
}
------
13.

PrintHeader();
PrintHeader();
Console.WriteLine("Основная часть программы");
PrintFooter();

void PrintHeader() {
    Console.WriteLine("^_^");
    Console.WriteLine("Лабораторная работа №13");
    Console.WriteLine("Дата формирования отчёта");
    Console.WriteLine("0_0");
}

void PrintFooter() {
    Console.WriteLine(">_<");
    Console.WriteLine("      Конец программы");
    Console.WriteLine("X_X");
}

------
void PrintStudentCard(string name, int age, string group) {
    Console.WriteLine($"Студент: {name}, возраст: {age}, группа: {group}");
}

PrintStudentCard("Егор", 18, "ИС-21");
PrintStudentCard("Валерия", 17, "ИС-22");
------
double CalculateScholarship(double baseAmount, double bonusPercent) {
    return baseAmount + baseAmount * bonusPercent / 100;
}

bool IsEligibleForBonus(double averageGrade) {
    return averageGrade >= 4.5;
}

double averageGrade = 4.6;
double result;

if (IsEligibleForBonus(averageGrade)) {
    result = CalculateScholarship(2000, 15);
} else {
    result = CalculateScholarship(2000, 0);
}

Console.WriteLine(result);
------
double CalculateAverageGrade(int[] grades) {
    int sum = 0;
    foreach (int grade in grades) {
        sum += grade;
    }
    return (double)sum / grades.Length;
}

int CountFives(int[] grades) {
    int count = 0;
    foreach (int grade in grades) {
        if (grade == 5) {
            count++;
        }
    }
    return count;
}

int[] grades = { 4, 5, 3, 5, 4 };
double average = CalculateAverageGrade(grades);
int fivesCount = CountFives(grades);

Console.WriteLine($"Средний балл: {average}, количество пятёрок: {fivesCount}");
------
А.
void PrintDivider() {
    Console.WriteLine("--------------------------------");
}

Console.WriteLine("Первый блок текста");
PrintDivider();
Console.WriteLine("Второй блок текста");
PrintDivider();
Console.WriteLine("Третий блок текста");
------
Б.
void PrintPerson(string name, int age) {
    Console.WriteLine($"Имя: {name}, возраст: {age}");
}

PrintPerson("Алексей", 19);
PrintPerson("Мария", 20);
PrintPerson("Дмитрий", 18);
------
В.
bool IsEven(int number) {
    return number % 2 == 0;
}

int num = 16;

if (IsEven(num)) {
    Console.WriteLine($"Число {num} чётное");
} else {
    Console.WriteLine($"Число {num} нечётное");
}
------
Г.
int FindMax(int[] numbers) {
    int max = numbers[0];
    foreach (int num in numbers) {
        if (num > max) {
            max = num;
        }
    }
    return max;
}

int[] values = { 7, 19, 3, 25, 11 };
Console.WriteLine($"Максимальное число: {FindMax(values)}");
------
9)
bool ContainsValue(int[] numbers, int target) {
    foreach (int num in numbers) {
        if (num == target) {
            return true;
        }
    }
    return false;
}

int[] numbers = { 12, 45, 7, 23, 89 };
int target = 23;

Console.WriteLine(ContainsValue(numbers, target) ? "Значение найдено" : "Значение не найдено");
------
16.

Console.Write("Сколько студентов в группе? ");
int studentsCount = int.Parse(Console.ReadLine());
int[] grades = new int[studentsCount];

for (int i = 0; i < grades.Length; i++) {
    Console.Write($"Оценка студента {i + 1}: ");
    grades[i] = int.Parse(Console.ReadLine());
}

int sum = 0;
foreach (int grade in grades) {
    Console.WriteLine(grade);
    sum += grade;
}

double average = (double)sum / grades.Length;
Console.WriteLine($"Средний балл группы: {average}");
------
int[] points = { 4, 7, 2, 9, 5 };

for (int i = 0; i < points.Length; i++) {
    if (points[i] < 10) {
        points[i] = points[i] + 1;
    }
}

foreach (int point in points) {
    Console.WriteLine(point);
}
------
int[] grades = { 4, 5, 3, 5, 4, 2 };

for (int i = 0; i < grades.Length - 1; i++) {
    for (int j = 0; j < grades.Length - 1 - i; j++) {
        if (grades[j] < grades[j + 1]) {
            int temp = grades[j];
            grades[j] = grades[j + 1];
            grades[j + 1] = temp;
        }
    }
}

foreach (int grade in grades) {
    Console.WriteLine(grade);
}
------
int[] GenerateScheduleSlots(int lessonsCount) {
    int[] slots = new int[lessonsCount];

    for (int i = 0; i < lessonsCount; i++) {
        slots[i] = i + 1;
    }

    return slots;
}

int[] GenerateEvenSlots(int lessonsCount) {
    int[] slots = new int[lessonsCount];

    for (int i = 0; i < lessonsCount; i++) {
        slots[i] = (i + 1) * 2;
    }

    return slots;
}

int[] evenSlots = GenerateEvenSlots(6);

foreach (int slot in evenSlots) {
    Console.WriteLine(slot);
}
------
А.
Console.Write("Введите число N: ");
int n = int.Parse(Console.ReadLine());
int[] squares = new int[n];

for (int i = 0; i < n; i++) {
    squares[i] = (i + 1) * (i + 1);
}

foreach (int num in squares) {
    Console.WriteLine(num);
}
------
Б.
int[] numbers = { 4, -7, 2, -9, 5, -1 };

for (int i = 0; i < numbers.Length; i++) {
    if (numbers[i] < 0) {
        numbers[i] = 0;
    }
}

foreach (int num in numbers) {
    Console.WriteLine(num);
}
------
В.
int[] numbers = { 5, 2, 8, 1, 9 };

for (int i = 0; i < numbers.Length - 1; i++) {
    for (int j = 0; j < numbers.Length - 1 - i; j++) {
        if (numbers[j] < numbers[j + 1]) {
            int temp = numbers[j];
            numbers[j] = numbers[j + 1];
            numbers[j + 1] = temp;
        }
    }
}

foreach (int num in numbers) {
    Console.WriteLine(num);
}
------
Г.
int[] GenerateEvenNumbers(int n) {
    int count = n / 2;
    int[] evens = new int[count];
    int index = 0;

    for (int i = 2; i <= n; i += 2) {
        evens[index] = i;
        index++;
    }

    return evens;
}

int[] evenArray = GenerateEvenNumbers(10);

foreach (int num in evenArray) {
    Console.WriteLine(num);
}
------
9)
int[] MergeArrays(int[] first, int[] second) {
    int[] merged = new int[first.Length + second.Length];

    for (int i = 0; i < first.Length; i++) {
        merged[i] = first[i];
    }

    for (int i = 0; i < second.Length; i++) {
        merged[first.Length + i] = second[i];
    }

    return merged;
}

int[] arr1 = { 1, 2, 3 };
int[] arr2 = { 4, 5, 6, 7 };
int[] result = MergeArrays(arr1, arr2);

foreach (int num in result) {
    Console.WriteLine(num);
}
------
(доп.)
string[] names = { "Аня", "Борис", "Вика", "Дима", "Егор" };
int[] scores = { 78, 95, 84, 62, 91 };

for (int i = 0; i < scores.Length - 1; i++) {
    for (int j = 0; j < scores.Length - 1 - i; j++) {
        if (scores[j] < scores[j + 1]) {
            int tempScore = scores[j];
            scores[j] = scores[j + 1];
            scores[j + 1] = tempScore;

            string tempName = names[j];
            names[j] = names[j + 1];
            names[j + 1] = tempName;
        }
    }
}

for (int i = 0; i < names.Length; i++) {
    Console.WriteLine($"{i + 1}. {names[i]} — {scores[i]}");
}
------
13.

PrintHeader();
PrintHeader();
Console.WriteLine("Основная часть программы");
PrintFooter();

void PrintHeader() {
    Console.WriteLine("^_^");
    Console.WriteLine("Лабораторная работа №13");
    Console.WriteLine("0_0");
}

void PrintFooter() {
    Console.WriteLine(">_<");
    Console.WriteLine("   Конец программы");
    Console.WriteLine("Дата формирования отчёта: 11.12.2026");
    Console.WriteLine("X_X");
}

------

void PrintStudentCard(string name, int age, string group) {
    Console.WriteLine($"Студент: {name}, возраст: {age}, группа: {group}");
}

PrintStudentCard("Егор", 18, "ИС-21");
PrintStudentCard("Валерия", 17, "ИС-22");

------
double CalculateScholarship(double baseAmount, double bonusPercent) {
    return baseAmount + baseAmount * bonusPercent / 100;
}

bool IsEligibleForBonus(double averageGrade) {
    return averageGrade >= 4.5;
}

double baseScholarship = 2000;
double studentAverage = 4.7;
double finalScholarship;

if (IsEligibleForBonus(studentAverage)) {
    finalScholarship = CalculateScholarship(baseScholarship, 15);
} else {
    finalScholarship = CalculateScholarship(baseScholarship, 0);
}

Console.WriteLine($"Итоговая стипендия: {finalScholarship}");
------

double CalculateAverageGrade(int[] grades) {
    int sum = 0;
    foreach (int grade in grades) {
        sum += grade;
    }
    return (double)sum / grades.Length;
}

int CountFives(int[] grades) {
    int count = 0;
    foreach (int grade in grades) {
        if (grade == 5) {
            count++;
        }
    }
    return count;
}

int[] grades = { 4, 5, 3, 5, 4 };
double average = CalculateAverageGrade(grades);
int fivesCount = CountFives(grades);

Console.WriteLine($"Средний балл: {average}");
Console.WriteLine($"Количество пятёрок: {fivesCount}");
------
Console.WriteLine("Начало списка");
PrintDivider();
Console.WriteLine("Пункт 1: Изучить методы");
PrintDivider();
Console.WriteLine("Пункт 2: Написать код");
PrintDivider();

void PrintDivider() {
    Console.WriteLine("--------------------");
}
------

int[] numbers = { 12, 45, 7, 89, 23 };
int maxNumber = FindMax(numbers);
Console.WriteLine($"Максимальное число в массиве: {maxNumber}");

int FindMax(int[] numbers) {
    int max = numbers[0];
    foreach (int number in numbers) {
        if (number > max) {
            max = number;
        }
    }
    return max;
}
------
int[] data = { 10, 25, 30, 42, 55 };
int searchTarget = 42;

bool isFound = ContainsValue(data, searchTarget);

if (isFound) {
    Console.WriteLine($"Число {searchTarget} найдено в массиве.");
} else {
    Console.WriteLine($"Число {searchTarget} отсутствует в массиве.");
}

bool ContainsValue(int[] numbers, int target) {
    foreach (int number in numbers) {
        if (number == target) {
            return true;
        }
    }
    return false;
}
------
14.


Console.Write("Сколько студентов в группе? ");
int studentsCount = int.Parse(Console.ReadLine());
int[] grades = new int[studentsCount];

for (int i = 0; i < grades.Length; i++) {
    Console.Write($"Оценка студента {i + 1}: ");
    grades[i] = int.Parse(Console.ReadLine());
}

int sum = 0;
foreach (int grade in grades) {
    Console.WriteLine(grade);
    sum += grade;
}

double average = (double)sum / grades.Length;
Console.WriteLine($"Средний балл группы: {average}");
------
int[] points = { 4, 7, 2, 9, 5 };

for (int i = 0; i < points.Length; i++) {
    if (points[i] < 10) {
        points[i] = points[i] + 1;
    }
}

foreach (int point in points) {
    Console.WriteLine(point);
}
------
int[] grades = { 4, 5, 3, 5, 4, 2 };

for (int i = 0; i < grades.Length - 1; i++) {
    for (int j = 0; j < grades.Length - 1 - i; j++) {
        if (grades[j] < grades[j + 1]) {
            int temp = grades[j];
            grades[j] = grades[j + 1];
            grades[j + 1] = temp;
        }
    }
}

foreach (int grade in grades) {
    Console.WriteLine(grade);
}
------
int[] GenerateScheduleSlots(int lessonsCount) {
    int[] slots = new int[lessonsCount];
    for (int i = 0; i < lessonsCount; i++) {
        slots[i] = i + 1;
    }
    return slots;
}

int[] GenerateEvenSlots(int lessonsCount) {
    int[] evenSlots = new int[lessonsCount];
    for (int i = 0; i < lessonsCount; i++) {
        evenSlots[i] = (i + 1) * 2;
    }
    return evenSlots;
}

int[] slots = GenerateScheduleSlots(6);
foreach (int slot in slots) {
    Console.WriteLine(slot);
}

Console.WriteLine("---");

int[] evenSlots = GenerateEvenSlots(6);
foreach (int slot in evenSlots) {
    Console.WriteLine(slot);
}
------
Console.Write("Введите число N: ");
int n = int.Parse(Console.ReadLine());
int[] squares = new int[n];

for (int i = 0; i < n; i++) {
    squares[i] = (i + 1) * (i + 1);
}

foreach (int square in squares) {
    Console.WriteLine(square);
}
------
int[] numbers = { 5, -3, 12, -8, 0, -1 };

for (int i = 0; i < numbers.Length; i++) {
    if (numbers[i] < 0) {
        numbers[i] = 0;
    }
}

foreach (int number in numbers) {
    Console.WriteLine(number);
}
------
int[] MergeArrays(int[] first, int[] second) {
    int[] result = new int[first.Length + second.Length];

    for (int i = 0; i < first.Length; i++) {
        result[i] = first[i];
    }

    for (int i = 0; i < second.Length; i++) {
        result[first.Length + i] = second[i];
    }

    return result;
}

int[] array1 = { 1, 2, 3 };
int[] array2 = { 4, 5, 6, 7 };
int[] merged = MergeArrays(array1, array2);

foreach (int item in merged) {
    Console.Write($"{item} ");
}
------
string[] names = { "Алексей", "Мария", "Иван", "Елена", "Дмитрий" };
int[] scores = { 78, 95, 84, 91, 67 };

for (int i = 0; i < scores.Length - 1; i++) {
    for (int j = 0; j < scores.Length - 1 - i; j++) {
        if (scores[j] < scores[j + 1]) {
            int tempScore = scores[j];
            scores[j] = scores[j + 1];
            scores[j + 1] = tempScore;
            string tempName = names[j];
            names[j] = names[j + 1];
            names[j + 1] = tempName;
        }
    }
}

for (int i = 0; i < names.Length; i++) {
    Console.WriteLine($"{i + 1}. {names[i]} — {scores[i]}");
}
------

17.
int[] scores = new int[7];

for (int i = 0; i < scores.Length; i++)
{
    Console.Write($"Результат {i + 1}: ");
    scores[i] = Convert.ToInt32(Console.ReadLine());
}

Console.WriteLine();
Console.WriteLine(">>> Анализ результатов <<<");
Console.WriteLine();
Console.WriteLine($"Сумма: {SumArray(scores)}");
Console.WriteLine($"Минимум: {FindMin(scores)}");
Console.WriteLine($"Максимум: {FindMax(scores)}");
Console.WriteLine($"Результатов 50 и больше: {CountAtLeast(scores, 50)}");
Console.WriteLine();

Console.Write("Какой результат найти: ");
int target = Convert.ToInt32(Console.ReadLine());
int foundIndex = FindIndex(scores, target);

if (foundIndex == -1)
{
    Console.WriteLine("Результат не найден");
}
else
{
    Console.WriteLine($"Первый индекс: {foundIndex}");
}

int SumArray(int[] numbers)
{
    int sum = 0;

    foreach (int number in numbers)
    {
        sum += number;
    }

    return sum;
}

int CountAtLeast(int[] numbers, int limit)
{
    int count = 0;

    foreach (int number in numbers)
    {
        if (number >= limit)
        {
            count++;
        }
    }

    return count;
}

int FindMax(int[] numbers)
{
    int max = numbers[0];

    for (int i = 1; i < numbers.Length; i++)
    {
        if (numbers[i] > max)
        {
            max = numbers[i];
        }
    }

    return max;
}

int FindMin(int[] numbers)
{
    int min = numbers[0];

    for (int i = 1; i < numbers.Length; i++)
    {
        if (numbers[i] < min)
        {
            min = numbers[i];
        }
    }

    return min;
}

int FindIndex(int[] numbers, int target)
{
    for (int i = 0; i < numbers.Length; i++)
    {
        if (numbers[i] == target)
        {
            return i;
        }
    }

    return -1;
}
------
double CalculateAverage(int[] numbers)
{
    int sum = SumArray(numbers);
    return (double)sum / numbers.Length;
}
------
19.
Console.Write("Введите строку: ");
string text = Console.ReadLine() ?? "";

Console.WriteLine();
Console.WriteLine(">>> Анализ строки <<<");
Console.WriteLine();
Console.WriteLine($"Исходная строка: [{text}]");
Console.WriteLine($"Длина: {text.Length}");
Console.WriteLine($"Букв: {CountLetters(text)}");
Console.WriteLine($"Цифр: {CountDigits(text)}");
Console.WriteLine($"Пробелов: {CountCharacter(text, ' ')}");
Console.WriteLine($"Слов: {CountWords(text)}");
Console.WriteLine($"Без пробелов по краям: [{text.Trim()}]");
Console.WriteLine($"Верхний регистр: [{text.ToUpper()}]");
Console.WriteLine($"Замена пробелов: [{text.Replace(' ', '_')}]");
Console.WriteLine();

Console.Write("Введите один символ для поиска: ");
char target = Convert.ToChar(Console.ReadLine());
int foundIndex = FindCharacterIndex(text, target);

if (foundIndex == -1)
{
    Console.WriteLine("Символ не найден");
}
else
{
    Console.WriteLine($"Первый индекс: {foundIndex}");
}

int CountCharacter(string text, char target)
{
    int count = 0;

    foreach (char symbol in text)
    {
        if (symbol == target)
        {
            count++;
        }
    }

    return count;
}

int CountDigits(string text)
{
    int count = 0;

    foreach (char symbol in text)
    {
        if (char.IsDigit(symbol))
        {
            count++;
        }
    }

    return count;
}

int CountLetters(string text)
{
    int count = 0;

    foreach (char symbol in text)
    {
        if (char.IsLetter(symbol))
        {
            count++;
        }
    }

    return count;
}

int FindCharacterIndex(string text, char target)
{
    for (int i = 0; i < text.Length; i++)
    {
        if (text[i] == target)
        {
            return i;
        }
    }

    return -1;
}

int CountWords(string text)
{
    string[] words = text.Split(' ', StringSplitOptions.RemoveEmptyEntries);
    return words.Length;
}
------
int CountVowels(string text)
{
    int count = 0;

    foreach (char symbol in text)
    {
        char lower = char.ToLowerInvariant(symbol);
        if (lower == 'а' || lower == 'е' || lower == 'ё' || lower == 'и' || lower == 'о' ||
            lower == 'у' || lower == 'ы' || lower == 'э' || lower == 'ю' || lower == 'я')
        {
            count++;
        }
    }

    return count;
}
------
21.

using System.Collections.Generic;

Console.Write("Сколько задач добавить сначала: ");
int count = Convert.ToInt32(Console.ReadLine());

List<string> tasks = new List<string>();

for (int i = 0; i < count; i++)
{
    Console.Write($"Задача {i + 1}: ");
    string title = Console.ReadLine() ?? "";
    tasks.Add(title);
}

// 1. Вывод исходного списка
Console.WriteLine();
PrintTasks(tasks);
Console.WriteLine();

// 2. Добавление новой задачи в конец
Console.Write("Новая задача для добавления в конец: ");
string newTask = Console.ReadLine() ?? "";
tasks.Add(newTask);
Console.WriteLine("Задача добавлена");
Console.WriteLine();

// 3. Вставка задачи по индексу
Console.Write("Задача для вставки: ");
string insertTitle = Console.ReadLine() ?? "";
Console.Write("Индекс вставки: ");
int insertIndex = Convert.ToInt32(Console.ReadLine());

if (InsertTaskSafe(tasks, insertIndex, insertTitle))
{
    Console.WriteLine("Задача вставлена");
}
else
{
    Console.WriteLine("Недопустимый индекс вставки");
}
Console.WriteLine();

// 4. Удаление задачи по названию
Console.Write("Название для удаления: ");
string removeTitle = Console.ReadLine() ?? "";

if (tasks.Remove(removeTitle))
{
    Console.WriteLine("Первое совпадение удалено");
}
else
{
    Console.WriteLine("Задача не найдена");
}
Console.WriteLine();

// 5. Удаление задачи по индексу
Console.Write("Индекс для удаления: ");
int removeIndex = Convert.ToInt32(Console.ReadLine());

if (RemoveTaskAtSafe(tasks, removeIndex))
{
    Console.WriteLine("Задача по индексу удалена");
}
else
{
    Console.WriteLine("Недопустимый индекс удаления");
}
Console.WriteLine();

// 6. Поиск задачи
Console.Write("Название для поиска: ");
string searchTitle = Console.ReadLine() ?? "";
int foundIndex = tasks.IndexOf(searchTitle);

if (foundIndex == -1)
{
    Console.WriteLine("Задача не найдена");
}
else
{
    Console.WriteLine($"Первый индекс: {foundIndex}");
}
Console.WriteLine();

// 7. Итоговый вывод
Console.WriteLine(">>> Итоговый список дел <<<");
Console.WriteLine();
Console.WriteLine($"Количество задач: {tasks.Count}");
PrintTasks(tasks);



bool InsertTaskSafe(List<string> tasks, int index, string title)
{
    if (index < 0 || index > tasks.Count)
    {
        return false;
    }

    tasks.Insert(index, title);
    return true;
}

bool RemoveTaskAtSafe(List<string> tasks, int index)
{
    if (index < 0 || index >= tasks.Count)
    {
        return false;
    }

    tasks.RemoveAt(index);
    return true;
}

void PrintTasks(List<string> tasks)
{
    if (tasks.Count == 0)
    {
        Console.WriteLine("Список пуст");
        return;
    }

    for (int i = 0; i < tasks.Count; i++)
    {
        Console.WriteLine($"{i}: {tasks[i]}");
    }
}
-----
// Вызов в основном коде:
Console.WriteLine();
Console.Write("Введите название задачи для подсчёта совпадений: ");
string countTitle = Console.ReadLine() ?? "";
Console.WriteLine($"Количество совпадений: {CountTask(tasks, countTitle)}");

// Метод внизу файла:
int CountTask(List<string> tasks, string title)
{
    int count = 0;

    foreach (string task in tasks)
    {
        if (task == title)
        {
            count++;
        }
    }

    return count;

------
22.

• Пункт 3:
	• Ошибка: Метод repeated.Add("код", 2); выбрасывает исключение, так как ключ "код" уже есть в словаре
	• Исправление: Изменить значение по ключу через квадратные скобки: repeated["код"] = 2;.
• Пункт 4:
	• Ошибка: Прямое обращение checkedWords["план"] вызывает исключение KeyNotFoundException, если ключа нет.
	• Исправление: Использовать безопасную проверку через if (checkedWords.TryGetValue("план", out int count)).
• Пункт 5:
	• Ошибка: В первой строке вывода вместо длины исходного массива используется размер множества (unique.Count), из-за чего оба числа равны 2.
	• Исправление: В первой строке вывести words.Length.
• Пункт 6:
	• Ошибка: Присваивание frequencies[word] = 1; каждый раз перезаписывает счётчик единицей вместо прибавления.
	• Исправление: Проверять наличие ключа через TryGetValue и увеличивать текущее значение на 1 (frequencies[word] = count + 1;).



------

using System.Collections.Generic;

// 1. Начальное множество исключений
HashSet<string> excludedWords = new HashSet<string> { "и", "в", "на" };

// 2. Добавление исключения
Console.Write("Слово для добавления в исключения: ");
string addWordInput = (Console.ReadLine() ?? "").Trim().ToLowerInvariant();

if (excludedWords.Add(addWordInput))
{
    Console.WriteLine("Исключение добавлено");
}
else
{
    Console.WriteLine("Такое исключение уже есть");
}

// 3. Удаление исключения
Console.Write("Слово для удаления из исключений: ");
string removeWordInput = (Console.ReadLine() ?? "").Trim().ToLowerInvariant();

if (excludedWords.Remove(removeWordInput))
{
    Console.WriteLine("Исключение удалено");
}
else
{
    Console.WriteLine("Такого исключения нет");
}

Console.WriteLine($"Количество исключений: {excludedWords.Count}");
Console.WriteLine();

// 4. Ввод и разделение исходной строки
Console.Write("Введите текст: ");
string text = Console.ReadLine() ?? "";

string[] words = text.ToLowerInvariant()
    .Split(' ', StringSplitOptions.RemoveEmptyEntries);

// 5. Подсчёт частот учтённых слов
Dictionary<string, int> frequencies = new Dictionary<string, int>();

foreach (string word in words)
{
    if (!excludedWords.Contains(word))
    {
        AddWord(frequencies, word);
    }
}

// 6. Вывод статистики и частот
int totalWords = words.Length;
int countedWords = SumFrequencies(frequencies);
int skippedWords = totalWords - countedWords;

Console.WriteLine();
Console.WriteLine(">>> Анализ слов <<<");
Console.WriteLine();
Console.WriteLine($"Исходная строка: [{text}]");
Console.WriteLine($"Всего слов: {totalWords}");
Console.WriteLine($"Пропущено слов: {skippedWords}");
Console.WriteLine($"Учтено слов: {countedWords}");
Console.WriteLine($"Разных учтённых слов: {frequencies.Count}");
Console.WriteLine();
Console.WriteLine("Частоты слов:");
PrintFrequencies(frequencies);
Console.WriteLine();

// 7. Поиск слова в словаре
Console.Write("Слово для поиска: ");
string searchWord = (Console.ReadLine() ?? "").Trim().ToLowerInvariant();

if (frequencies.TryGetValue(searchWord, out int occurrences))
{
    Console.WriteLine($"Количество вхождений: {occurrences}");
}
else
{
    Console.WriteLine("Слово не найдено");
}



void PrintFrequencies(Dictionary<string, int> frequencies)
{
    if (frequencies.Count == 0)
    {
        Console.WriteLine("Нет слов для анализа");
        return;
    }

    foreach (KeyValuePair<string, int> entry in frequencies)
    {
        Console.WriteLine($"{entry.Key}: {entry.Value}");
    }
}

void AddWord(Dictionary<string, int> frequencies, string word)
{
    if (frequencies.TryGetValue(word, out int count))
    {
        frequencies[word] = count + 1;
    }
    else
    {
        frequencies.Add(word, 1);
    }
}

int SumFrequencies(Dictionary<string, int> frequencies)
{
    int total = 0;

    foreach (int count in frequencies.Values)
    {
        total += count;
    }

    return total;
}
------

Console.WriteLine();
Console.Write("Введите минимальную частоту (limit): ");
int limit = Convert.ToInt32(Console.ReadLine());
Console.WriteLine($"Количество разных слов с частотой не меньше {limit}: {CountFrequentWords(frequencies, limit)}");


int CountFrequentWords(Dictionary<string, int> frequencies, int limit)
{
    int count = 0;

    foreach (int frequency in frequencies.Values)
    {
        if (frequency >= limit)
        {
            count++;
        }
    }

    return count;
}
------
25.
• Пункт 3:
	• Ошибка: Вызов int.Parse() находится до блока try, поэтому при вводе текста программа аварийно завершается до того, как управление дойдёт до catch
	• Исправление: Перенести запрос и int.Parse() внутрь блока try
• Пункт 5:
	• Ошибка: scores.Add(score); выполняется раньше проверки if (score < 0 || score > 100), поэтому некорректное значение успевает попасть в список до выброса исключения.
	• Исправление: Поставить проверку if и throw перед вызовом scores.Add(score);
• Пункт 7:
	• Ошибка: Возвращаемое значение bool от int.TryParse() не проверяется, поэтому при неудаче переменная number получает значение по умолчанию 0, и программа выводит его как корректное
	• Исправление: Поместить вызов в условие if (int.TryParse(input, out int number)) и выводить ошибку в ветке else
-------
using System.Collections.Generic;

int count = ReadCount();
List<int> scores = new List<int>();
int errors = 0;

while (scores.Count < count)
{
    try
    {
        Console.Write($"Результат {scores.Count + 1}: ");
        int score = int.Parse(Console.ReadLine() ?? "");
        AddScore(scores, score);
        Console.WriteLine("Результат сохранён");
    }
    catch (FormatException)
    {
        errors++;
        Console.WriteLine("Ошибка: введите целое число");
    }
    catch (OverflowException)
    {
        errors++;
        Console.WriteLine("Ошибка: число вне диапазона int");
    }
    catch (ArgumentOutOfRangeException)
    {
        errors++;
        Console.WriteLine("Ошибка: результат должен быть от 0 до 100");
    }
    finally
    {
        Console.WriteLine("Попытка ввода завершена");
    }
}

Console.WriteLine();
Console.WriteLine(">>> Итоги ввода <<<");
Console.WriteLine();
Console.WriteLine($"Сохранено результатов: {scores.Count}");
Console.WriteLine($"Ошибок ввода результатов: {errors}");
Console.WriteLine("Результаты:");

if (scores.Count == 0)
{
    Console.WriteLine("Список пуст");
    Console.WriteLine("Сумма: 0");
    Console.WriteLine("Среднее не вычисляется: список пуст");
}
else
{
    for (int i = 0; i < scores.Count; i++)
    {
        Console.WriteLine($"{i}: {scores[i]}");
    }

    int sum = SumScores(scores);
    double average = (double)sum / scores.Count;

    Console.WriteLine($"Сумма: {sum}");
    Console.WriteLine($"Среднее: {average}");
}



int ReadCount()
{
    while (true)
    {
        Console.Write("Сколько результатов сохранить (0–10): ");
        string input = Console.ReadLine() ?? "";

        if (int.TryParse(input, out int count) && count >= 0 && count <= 10)
        {
            return count;
        }

        Console.WriteLine("Введите целое число от 0 до 10");
    }
}

void AddScore(List<int> scores, int score)
{
    if (score < 0 || score > 100)
    {
        throw new ArgumentOutOfRangeException(
            nameof(score), "Результат должен быть от 0 до 100");
    }

    scores.Add(score);
}

int SumScores(List<int> scores)
{
    int sum = 0;

    foreach (int score in scores)
    {
        sum += score;
    }

    return sum;
}
------
1. С какой строки продолжается выполнение после обработанного исключения?
	• Ответ: Программа продолжает работу со следующей строки после всей конструкции try-catch-finally, пропуская оставшиеся команды внутри блока try после места возникновения ошибки
2. Для чего нужен finally и почему он не заменяет catch?
	• Ответ: Блок finally нужен для выполнения обязательных завершающих действий в любом случае была ошибка или нет. Он не заменяет catch, так как не перехватывает и не обезвреживает само исключение.
3. Когда удобнее использовать TryParse вместо Parse с обработкой исключения?
	• Ответ: TryParse удобнее применять при обычном пользовательском вводе, когда опечатки или некорректные числа ситуация, которую проще проверить через обычное условие if, не создавая лишней нагрузки от генерации
------

try
{
    double average = CalculateAverage(scores);
    Console.WriteLine($"Среднее: {average}");
}
catch (InvalidOperationException)
{
    Console.WriteLine("Среднее не вычисляется: список пуст");
}

double CalculateAverage(List<int> scores)
{
    if (scores.Count == 0)
    {
        throw new InvalidOperationException("Список пуст");
    }

    int sum = SumScores(scores);
    return (double)sum / scores.Count;
}
------
26.
• Пункт 4:
	• Ошибка: Второй вызов File.WriteAllText(...) перезаписывает файл целиком, стирая "Запись 1"
	• Исправление: Заменить второй вызов на добавление в конец файла: File.AppendAllText(historyExamplePath, "Запись 2" + Environment.NewLine, Encoding.UTF8);
• Пункт 5:
	• Ошибка: Вызов int.Parse(line) выбрасывает исключение на строках вроде "abc" или "" и прерывает весь цикл
	• Исправление: Заменить на безопасную проверку через if (int.TryParse(line, out int score) && score >= 0 && score <= 100)
------
using System.Collections.Generic;
using System.IO;
using System.Text;

string dataDirectory = "data";
string inputPath = Path.Combine(dataDirectory, "scores.txt");
string reportPath = Path.Combine(dataDirectory, "report.txt");
string historyPath = Path.Combine(dataDirectory, "history.txt");

try
{
    Directory.CreateDirectory(dataDirectory);
    Console.WriteLine($"Входной файл: {Path.GetFullPath(inputPath)}");

    if (!File.Exists(inputPath))
    {
        Console.WriteLine("Входной файл не найден или недоступен");
        return;
    }

    string[] lines = File.ReadAllLines(inputPath, Encoding.UTF8);
    List<int> scores = ParseScores(lines);
    int skipped = lines.Length - scores.Count;
    List<string> report = BuildReport(scores, skipped);

    File.WriteAllLines(reportPath, report, Encoding.UTF8);

    string historyEntry = $"Сохранено: {scores.Count}; пропущено: {skipped}; сумма: {SumScores(scores)}";
    File.AppendAllText(historyPath, historyEntry + Environment.NewLine, Encoding.UTF8);

    Console.WriteLine(">>> Отчёт по файлу <<<");

    foreach (string line in report)
    {
        Console.WriteLine(line);
    }

    Console.WriteLine($"Отчёт сохранён: {Path.GetFullPath(reportPath)}");
    Console.WriteLine($"История дополнена: {Path.GetFullPath(historyPath)}");
}
catch (FileNotFoundException)
{
    Console.WriteLine("Файл для чтения не найден");
}
catch (UnauthorizedAccessException)
{
    Console.WriteLine("Нет доступа к файлу или папке");
}
catch (IOException)
{
    Console.WriteLine("Ошибка чтения или записи файла");
}



List<int> ParseScores(string[] lines)
{
    List<int> scores = new List<int>();

    foreach (string line in lines)
    {
        if (int.TryParse(line, out int score) && score >= 0 && score <= 100)
        {
            scores.Add(score);
        }
    }

    return scores;
}

int SumScores(List<int> scores)
{
    int sum = 0;

    foreach (int score in scores)
    {
        sum += score;
    }

    return sum;
}

List<string> BuildReport(List<int> scores, int skipped)
{
    List<string> report = new List<string>();
    int sum = SumScores(scores);

    report.Add($"Сохранено результатов: {scores.Count}");
    report.Add($"Пропущено строк: {skipped}");
    report.Add($"Сумма: {sum}");

    if (scores.Count == 0)
    {
        report.Add("Среднее не вычисляется: список пуст");
        report.Add("Результаты:");
        report.Add("Список пуст");
    }
    else
    {
        double average = (double)sum / scores.Count;
        report.Add($"Среднее: {average}");
        report.Add("Результаты:");

        foreach (int score in scores)
        {
            report.Add(score.ToString());
        }
    }

    return report;
}
------
1. От какой папки отсчитывается относительный путь?
	• Ответ: Относительный путь отсчитывается от текущей рабочей папки, из которой запущена программа
2. Чем отличаются WriteAllText и AppendAllText?
	• Ответ: WriteAllText создаёт новый файл или полностью перезаписывает существующий с нуля, а AppendAllText дописывает новые данные в самый конец файла, сохраняя старое содержимое
3. Чем ошибка чтения файла отличается от некорректной строки внутри файла?
	• Ответ: Ошибка чтения возникает на уровне файловой системы и вызывает исключение IOException, а некорректная строка это неподходящий текст внутри успешно открытого файла, который отсеивается проверкой TryParse
------
string validScoresPath = Path.Combine(dataDirectory, "valid-scores.txt");
SaveValidScores(validScoresPath, scores);

void SaveValidScores(string path, List<int> scores)
{
    List<string> validLines = new List<string>();

    foreach (int score in scores)
    {
        validLines.Add(score.ToString());
    }

    File.WriteAllLines(path, validLines, Encoding.UTF8);
}
------
27.
• Пункт 2;
	• Ошибка: Использованы одинарные кавычки 'анна' вместо двойных и оставлена лишняя запятая после последнего элемента 90
	• Исправление: {"анна": 80, "борис": 90}
• Пункт 5:
	• Ошибка: Вызов resultsExample.ToString() возвращает только системное имя типа коллекции, а не её данные
	• Исправление: Использовать JsonSerializer.Serialize(resultsExample)
• Пункт 7:
	• Ошибка: В блоке catch (JsonException) создаётся пустой словарь, а затем после блока try-catch он сохраняется в файл, уничтожая исходные данные с опечаткой
	• Исправление: Внутри catch (JsonException) вывести сообщение "Ошибка JSON: журнал не изменён" и сразу завершить работу через return;
------
using System.Collections.Generic;
using System.IO;
using System.Text;
using System.Text.Json;

string dataDirectory = "data";
string path = Path.Combine(dataDirectory, "results.json");

try
{
    Directory.CreateDirectory(dataDirectory);
    Dictionary<string, int> results;

    try
    {
        results = LoadResults(path);
    }
    catch (FileNotFoundException)
    {
        results = new Dictionary<string, int>();
        Console.WriteLine("Файл журнала отсутствует. Создан новый журнал в памяти");
    }

    Console.WriteLine($"Загружено участников: {results.Count}");
    PrintResults(results);
    Console.WriteLine();
    Console.Write("Имя для добавления или обновления: ");
    string addName = (Console.ReadLine() ?? "").Trim().ToLowerInvariant();
    int score = ReadScore();

    if (results.ContainsKey(addName))
    {
        results[addName] = score;
        Console.WriteLine("Результат обновлён");
    }
    else
    {
        results[addName] = score;
        Console.WriteLine("Участник добавлен");
    }
    Console.WriteLine();
    Console.Write("Имя для удаления: ");
    string removeName = (Console.ReadLine() ?? "").Trim().ToLowerInvariant();

    if (results.Remove(removeName))
    {
        Console.WriteLine("Участник удалён");
    }
    else
    {
        Console.WriteLine("Участник не найден");
    }
    Console.WriteLine();
    Console.Write("Имя для поиска: ");
    string searchName = (Console.ReadLine() ?? "").Trim().ToLowerInvariant();

    if (results.TryGetValue(searchName, out int foundScore))
    {
        Console.WriteLine($"Результат: {foundScore}");
    }
    else
    {
        Console.WriteLine("Участник не найден");
    }
    Console.WriteLine();
    SaveResults(path, results);
    Dictionary<string, int> restored = LoadResults(path);

    Console.WriteLine(">>> Журнал после чтения из файла <<<");
    Console.WriteLine($"Количество участников: {restored.Count}");
    PrintResults(restored);
    Console.WriteLine($"Журнал сохранён: {Path.GetFullPath(path)}");
}
catch (JsonException)
{
    Console.WriteLine("Ошибка JSON: проверьте содержимое журнала");
}
catch (InvalidDataException)
{
    Console.WriteLine("Недопустимые данные журнала: проверьте имена и диапазон 0–100");
}
catch (FileNotFoundException)
{
    Console.WriteLine("Файл не найден при повторном чтении журнала");
}
catch (UnauthorizedAccessException)
{
    Console.WriteLine("Нет доступа к файлу или папке");
}
catch (IOException)
{
    Console.WriteLine("Ошибка чтения или записи файла");
}



int ReadScore()
{
    while (true)
    {
        Console.Write("Результат (0–100): ");
        string input = Console.ReadLine() ?? "";

        if (int.TryParse(input, out int score) && score >= 0 && score <= 100)
        {
            return score;
        }

        Console.WriteLine("Введите целое число от 0 до 100");
    }
}

void PrintResults(Dictionary<string, int> results)
{
    if (results.Count == 0)
    {
        Console.WriteLine("Журнал пуст");
        return;
    }

    foreach (KeyValuePair<string, int> entry in results)
    {
        Console.WriteLine($"{entry.Key}: {entry.Value}");
    }
}

void SaveResults(string path, Dictionary<string, int> results)
{
    JsonSerializerOptions options = new JsonSerializerOptions
    {
        WriteIndented = true
    };

    string json = JsonSerializer.Serialize(results, options);
    File.WriteAllText(path, json, Encoding.UTF8);
}

Dictionary<string, int> LoadResults(string path)
{
    string json = File.ReadAllText(path, Encoding.UTF8);

    Dictionary<string, int> results =
        JsonSerializer.Deserialize<Dictionary<string, int>>(json)
        ?? throw new JsonException("Ожидается объект результатов, а не null");

    foreach (KeyValuePair<string, int> entry in results)
    {
        if (entry.Key.Length == 0 ||
            entry.Key != entry.Key.Trim().ToLowerInvariant() ||
            entry.Value < 0 || entry.Value > 100)
        {
            throw new InvalidDataException("Недопустимое имя или результат в журнале");
        }
    }

    return results;
}
------
1. Чем сериализация отличается от записи файла?
	• Ответ: Сериализация преобразует объекты и коллекции программы в текстовую строку формата JSON в памяти, а запись файла сохраняет эту готовую строку на диск по указанному пути
2. Почему {}, [] и null нельзя считать одинаковым пустым журналом?
	• Ответ: {} - это пустой JSON-объект (подходит для словаря), [] - пустой JSON-массив, а null означает полное отсутствие какого-либо объекта, что вызывает ошибку при ожидании коллекции
3. Почему после ошибки чтения JSON нельзя сразу сохранять пустой словарь в тот же файл?
	• Ответ: Перезапись файла пустым словарём безвозвратно удалит данные пользователя, которые могли сохраниться в файле, если в нём просто была допущена небольшая синтаксическая опечатка
------
Console.WriteLine();
Console.Write("Введите минимальный результат для отбора (0–100): ");
int limit = Convert.ToInt32(Console.ReadLine());
Dictionary<string, int> selected = SelectResults(restored, limit);
string selectedPath = Path.Combine(dataDirectory, "selected-results.json");
SaveResults(selectedPath, selected);
Console.WriteLine($"Отобранные результаты сохранены: {Path.GetFullPath(selectedPath)}");
Dictionary<string, int> SelectResults(Dictionary<string, int> results, int limit)
{
    Dictionary<string, int> selected = new Dictionary<string, int>();

    foreach (KeyValuePair<string, int> entry in results)
    {
        if (entry.Value >= limit)
        {
            selected.Add(entry.Key, entry.Value);
        }
    }

    return selected;
}
------
