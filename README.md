# Лабораторная работа: Настройка OSPFv2 для одной области

## Цель работы
1. Создать сеть и выполнить базовую настройку устройств.
2. Настроить и проверить базовую работу OSPFv2 для одной области.
3. Оптимизировать конфигурацию OSPFv2 (приоритет DR, таймеры, маршрут по умолчанию, тип сети point-to-point, пассивный интерфейс, reference bandwidth).

## Топология сети

<img width="490" height="99" alt="image" src="https://github.com/user-attachments/assets/c8420e05-adef-4af2-81c2-dff5c437dd5a" />

## Таблица адресации

| Устройство | Интерфейс   | IP-адрес      | Маска подсети   |
|-|-|-|-|
| R1 | G0/0/1 | 10.53.0.1 | 255.255.255.0 |
| R1 | Loopback 1 | 172.16.1.1 | 255.255.255.0 |
| R2 | G0/0/1 | 10.53.0.2 | 255.255.255.0 |
| R2 | Loopback 1 | 192.168.1.1 | 255.255.255.0 |

## Необходимое оборудование (Cisco Packet Tracer)
- 2 маршрутизатора Cisco 4331
- 2 коммутатора Cisco 2960
- Кабели Copper Straight-Through

## Конфигурация устройств

### Базовая настройка коммутаторов S1 и S2 (одинаковая)
```
enable
configure terminal
hostname S1
ip domain-lookup no
enable secret class
line console 0
password cisco
login
exit
line vty 0 15
password cisco
login
exit
service password-encryption
banner motd #go away!#
end
wr
```
Для S2 соответственно ```hostname S2```

### Базовая настройка маршрутизатора R1

```
enable
configure terminal
hostname R1
ip domain-lookup no
enable secret class
line console 0
password cisco
login
exit
line vty 0 4
password cisco
login
exit
service password-encryption
banner motd #go away!#

interface g0/0/1
ip address 10.53.0.1 255.255.255.0
no shutdown

interface loopback 1
ip address 172.16.1.1 255.255.255.0

router ospf 56
router-id 1.1.1.1
network 10.53.0.0 0.0.0.255 area 0

end
wr
```

### Базовая настройка маршрутизатора R2

```
enable
configure terminal
hostname R2
ip domain-lookup no
enable secret class
line console 0
password cisco
login
exit
line vty 0 4
password cisco
login
exit
service password-encryption
banner motd #go away!#

interface g0/0/1
ip address 10.53.0.2 255.255.255.0
no shutdown

interface loopback 1
ip address 192.168.1.1 255.255.255.0

router ospf 56
router-id 2.2.2.2
network 10.53.0.0 0.0.0.255 area 0
network 192.168.1.0 0.0.0.255 area 0

end
wr
```

## Проверка базовой работы OSPF

После настройки выполняем проверочные команды.

### `show ip ospf neighbor` на R1

<img width="608" height="72" alt="image" src="https://github.com/user-attachments/assets/108cbde8-cad9-4e41-bc43-776505bcff71" />

**Вывод:** В моей лабораторной среде после базовой настройки R1 стал DR, а R2 — BDR. Это связано с порядком запуска процессов OSPF (R1 запустился первым). Согласно теории, при равных приоритетах DR должен выбираться по наибольшему router-id, то есть R2. Однако на практике OSPF не переизбирает DR, если он уже существует. Поэтому в данном случае DR = R1. Далее мы принудительно закрепим R1 в роли DR, установив его приоритет 50, чтобы избежать неопределённости.

<img width="632" height="237" alt="image" src="https://github.com/user-attachments/assets/f6a9efad-88c6-4687-8591-16b5a1955959" />

**Вывод:** После выполнения ```clear ip ospf process``` на обоих маршрутизаторах OSPF-процессы были перезапущены, и произошли повторные выборы DR/BDR. Теперь сосед R2 отображается в состоянии FULL/DR, то есть R2 стал DR, а R1 — BDR. Это соответствует теории: при равных приоритетах DR выбирается по наибольшему router-id, которым является R2 (2.2.2.2 > 1.1.1.1).
Данный пример наглядно демонстрирует, что порядок запуска OSPF-процессов влияет на результат выборов, и только принудительный сброс или явное изменение приоритетов гарантирует предсказуемое распределение ролей.
Чтобы R1 оставался DR независимо от порядка перезапусков, далее мы установим на его интерфейсе G0/0/1 приоритет 50.

### `show ip route ospf` на R1

<img width="524" height="46" alt="image" src="https://github.com/user-attachments/assets/94d84ee1-4b8b-4fe6-b76c-cc879620c2bd" />

Сеть loopback R2 появилась как маршрут к хосту (/32).

### Ping с R1 до loopback R2

<img width="490" height="86" alt="image" src="https://github.com/user-attachments/assets/3709168f-c718-41ea-99a2-d0efd499f27b" />

**Результат:** Успешно.

## Оптимизация конфигурации OSPFv2

### Настройки оптимизации

#### На R1
```
configure terminal
interface g0/0/1
ip ospf priority 50
ip ospf hello-interval 30
ip ospf dead-interval 120
exit

ip route 0.0.0.0 0.0.0.0 loopback 1
router ospf 56
default-information originate
exit

router ospf 56
auto-cost reference-bandwidth 10000
exit
end
clear ip ospf process
wr
```

#### На R2
```
configure terminal
interface loopback 1
ip ospf network point-to-point
exit

router ospf 56
passive-interface loopback 1
exit

interface g0/0/1
ip ospf hello-interval 30
ip ospf dead-interval 120
exit

router ospf 56
auto-cost reference-bandwidth 10000
exit
end
clear ip ospf process
wr
```

### Проверка оптимизации

#### 1. Приоритет и таймеры на интерфейсе R1 G0/0/1

<img width="509" height="236" alt="image" src="https://github.com/user-attachments/assets/7c899aeb-e3ee-4457-97d3-6e7d06123d8e" />

**Вывод:** Приоритет 50, R1 — DR, Hello 30, Dead 120.

#### 2. Таблица маршрутизации OSPF на R1 после оптимизации

<img width="507" height="27" alt="image" src="https://github.com/user-attachments/assets/1d0f973b-2618-4c3b-a28e-38ea077b2296" />

**Изменения:**  
- Маска сети стала /24 (вместо /32) благодаря команде `ip ospf network point-to-point` на loopback R2.  
- Метрика могла измениться из-за `auto-cost reference-bandwidth 10000`. При reference-bandwidth по умолчанию (100 Мбит/с) стоимость GigabitEthernet = 1. При новой reference-bandwidth 10000 Мбит/с стоимость = 10000/1000 = 10. Стоимость loopback point-to-point = 1. Итого 10+1=11.

#### 3. Таблица маршрутизации OSPF на R2

<img width="487" height="30" alt="image" src="https://github.com/user-attachments/assets/8d674ea1-1123-46b9-b9aa-2c3057937a0c" />

**Вывод:** Только маршрут по умолчанию, распространяемый R1. Сеть loopback R1 (172.16.1.0/24) не анонсируется в OSPF, так как на R1 нет сети в OSPF для этого интерфейса (он используется только для статического маршрута по умолчанию).

#### 4. Ping с R2 до loopback R1

<img width="491" height="89" alt="image" src="https://github.com/user-attachments/assets/89c9e41b-4d4d-44a6-8f8d-90ab19e409b3" />

**Результат:** Успешно, маршрут по умолчанию работает.

## Ответы на вопросы

### Вопрос 1. Какой маршрутизатор является DR? BDR? Каковы критерии отбора?

**Ответ:**  
- В **базовой конфигурации** (без изменения приоритетов) оба маршрутизатора имеют приоритет 1. DR выбирается на основе наивысшего router-id. Router-id R2 = 2.2.2.2, R1 = 1.1.1.1, поэтому **DR = R2, BDR = R1**.  
- **После оптимизации** на R1 приоритет установлен в 50, на R2 остался 1. Приоритет R1 выше, поэтому **DR = R1, BDR = R2**.  
- **Критерии выбора:**  
  1. Наивысший приоритет OSPF на интерфейсе.  
  2. При равном приоритете — наивысший router-id.

### Вопрос 2. Почему стоимость OSPF для маршрута по умолчанию отличается от стоимости OSPF в R1 для сети 192.168.1.0/24?

**Ответ:**  
- Стоимость OSPF вычисляется как `reference-bandwidth / bandwidth интерфейса`.  
- **Маршрут по умолчанию (0.0.0.0/0)** генерируется на R1 командой `default-information originate` и распространяется как внешний маршрут типа E2. Его начальная метрика (по умолчанию 1) не зависит от стоимости интерфейса, если не указано иное. В нашем случае он появился с метрикой 1.  
- **Сеть 192.168.1.0/24** (loopback R2) — это внутренний маршрут OSPF. Его стоимость складывается из стоимости исходящего интерфейса от R1 до R2 (G0/0/1 на R1, стоимость 10 после изменения reference-bandwidth) и стоимости интерфейса loopback на R2, который после перевода в режим point-to-point имеет стоимость 1. Итого 11.  
- Различие объясняется тем, что маршрут по умолчанию — внешний (E2), его метрика не суммирует стоимость пути по умолчанию, в то время как внутренний маршрут суммирует все стоимости вдоль пути.

## Вывод

В ходе лабораторной работы были выполнены следующие задачи:

1. Создана сеть и выполнена базовая настройка маршрутизаторов и коммутаторов (имена, пароли, баннер, отключение DNS).
2. Настроен протокол OSPFv2 для одной области (процесс 56, router-id, объявление сетей).
3. Проверена базовая работа OSPF: установление соседства, появление маршрутов, доступность по ping.
4. Выполнена оптимизация OSPF:
   - Изменён приоритет OSPF на R1 для гарантированного назначения его DR.
   - Настроены таймеры Hello 30 секунд и Dead 120 секунд.
   - Создан статический маршрут по умолчанию на R1 и распространён в OSPF.
   - Loopback R2 переведён в режим point-to-point для корректного объявления маски подсети.
   - Loopback R2 сделан пассивным интерфейсом для предотвращения отправки Hello-пакетов.
   - Изменена опорная полоса пропускания (reference-bandwidth) для учёта современных скоростей.
5. Проведена итоговая проверка, подтверждающая корректность оптимизации.
