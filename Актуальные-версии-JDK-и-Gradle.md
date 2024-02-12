## В настоящее время основными для нас являются:

**JDK: Java 17**

**Gradle: 7.4+**

## LTS версии Java и совместимость с библиотеками и инструментами

Для избегания проблем с совместимостью рекомендуется придерживаться LTS версий Java (LTS = Long Term Support, Долгосрочная поддержка). 

Инструменты и библиотеки нередко поддерживают самую новую Java с некоторым запаздыванием, поэтому без крайней необходимости за самую новую браться не стоит пока не пройдёт несколько месяцев, или даже пол-года. 

Java 17 и Java 21 -- LTS версии, но от выхода Java 21 до её поддержки всеми проходит некоторое вермя. 

## Совместимость с Gradle

При выборе версий Java-JDK и сборщика проектов Gradle, который используется в новых проектах, надо учитывать [матрицу совместимости (Gradle Compatibility Matrix)](https://docs.gradle.org/current/userguide/compatibility.html). Эта матрица информирует какие версии Java какими версиями Gradle поддерживаются. Самые новые версии Java могут не поддерживаться прежними или даже текущей версией Gradle. 

Первая версия Gradle которая стала поддерживать Java 17 -- 7.3 (рекомендуется 7.4+). 
Первая версия Gradle которая стала поддерживать Java 21 -- 8.5 . 


## Ссылки на страницы загрузки cвободных версий JDK:

Ввиду изменений лицензионной политики Oracle, как и ряд компаний, мы рекомендуем JDK с открытыми лицензиями и без лицензионных ограничений.

[Amazon Corretto](https://aws.amazon.com/corretto/?filtered-posts.sort-by=item.additionalFields.createdDate&filtered-posts.sort-order=desc)

[Eclipse Temurin / OpenJDK, Adoptium](https://adoptium.net/temurin/releases/?version=17)

[Liberica JDK](https://bell-sw.com/pages/downloads/#jdk-17-lts)

[IBM Semeru Runtimes](https://developer.ibm.com/languages/java/semeru-runtimes/downloads/) 

## Совместимость с Selenide

Библиотека управления браузером Selenide -- одна из основных в нашем курсе. С версии библиотеки 7.0.0 минимальная версия Java поддерживающая Selenide -- [это Java 17](https://ru.selenide.org/2023/10/25/selenide-7.0.0/). 
