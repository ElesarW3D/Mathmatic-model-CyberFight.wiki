# CyberFight

## Описание игры
Игра CyberFight представляет собой сопротивление двух разработчиков. Изначально они попадают в ограниченное информационное поле, где должны развиваться и добывать байты - это самый важный ресурс в игре. В развитии программистам помогают:<br>
1. встроенный API;<br>
2. дерево информационных объектов, каждый из которых обладает уникальными возможностями.<br>
В процессе развития стратегии наступает момент активного противостояния соперников. Так как их ресурсы, байты, являются противоположными. 
## Цель игры
Чтобы стать победителем нужно уничтожить все [байты](https://github.com/ElesarW3D/Mathmatic-model-CyberFight/wiki/%D0%91%D0%B0%D0%B9%D1%82%D1%8B) противника.

## Начало
Игра начинается с поле в 8x8 = 256 клеток. В одной из клеток, выбранной случайным образом, находится ваша [фабрика](https://github.com/ElesarW3D/Mathmatic-model-CyberFight/wiki/%D0%A4%D0%B0%D0%B1%D1%80%D0%B8%D0%BA%D0%B0), а в другой такой же клетке - [фабрика](https://github.com/ElesarW3D/Mathmatic-model-CyberFight/wiki/%D0%A4%D0%B0%D0%B1%D1%80%D0%B8%D0%BA%D0%B0) противника.
## Атака противника
В игре есть встроенный API, который обладает методом Move. Задачами этого метода являются перемещение байт из одной ячейки в другую. Если они попадают в клетку противника, то происходит [атака](https://github.com/ElesarW3D/Mathmatic-model-CyberFight/wiki/%D0%90%D1%82%D0%B0%D0%BA%D0%B0-%D0%BF%D1%80%D0%BE%D1%82%D0%B8%D0%B2%D0%BD%D0%B8%D0%BA%D0%B0) его [байт](https://github.com/ElesarW3D/Mathmatic-model-CyberFight/wiki/%D0%91%D0%B0%D0%B9%D1%82%D1%8B)
## Добыча ресурсов
Чтобы победить противника, необходимо качественнее, чем он добывать ресурсы.
В игре CyberFight [ресурсом](https://github.com/ElesarW3D/Mathmatic-model-CyberFight/wiki/%D0%A0%D0%B5%D1%81%D1%83%D1%80%D1%81%D1%8B) который можно  добывать являются байты. Чтобы получать их больше в свое распоряжение необходимо развивать ячейки до информационных объектов, таких как фабрика и унаследованных от неё.

## Типы информационных объектов
В каждой игровой ячейке может располагаться информационный объект.<br>
Все объекты составляют дерево. Корневой узел дерева - [кластер](https://github.com/ElesarW3D/Mathmatic-model-CyberFight/wiki/%D0%9A%D0%BB%D0%B0%D1%81%D1%82%D0%B5%D1%80). Его внутренний узел - [фабрика](https://github.com/ElesarW3D/Mathmatic-model-CyberFight/wiki/%D0%A4%D0%B0%D0%B1%D1%80%D0%B8%D0%BA%D0%B0). Фабрика является родителем следующих объектов:<Br>
1. [Бластер](https://github.com/ElesarW3D/Mathmatic-model-CyberFight/wiki/%D0%91%D0%BB%D0%B0%D1%81%D1%82%D0%B5%D1%80)<br>
2. [Усилитель](https://github.com/ElesarW3D/Mathmatic-model-CyberFight/wiki/%D0%A3%D1%81%D0%B8%D0%BB%D0%B8%D1%82%D0%B5%D0%BB%D1%8C)<br>
3. [Сканер](https://github.com/ElesarW3D/Mathmatic-model-CyberFight/wiki/%D0%A1%D0%BA%D0%B0%D0%BD%D0%B5%D1%80)<br>
4. [Защитник](https://github.com/ElesarW3D/Mathmatic-model-CyberFight/wiki/%D0%97%D0%B0%D1%89%D0%B8%D1%82%D0%BD%D0%B8%D0%BA)<br>
5. [Выключатель](https://github.com/ElesarW3D/Mathmatic-model-CyberFight/wiki/%D0%91%D0%BB%D0%BE%D0%BA%D0%B8%D1%80%D0%BE%D0%B2%D1%89%D0%B8%D0%BA)<br>
6. [Генератор](https://github.com/ElesarW3D/Mathmatic-model-CyberFight/wiki/%D0%93%D0%B5%D0%BD%D0%B5%D1%80%D0%B0%D1%82%D0%BE%D1%80)