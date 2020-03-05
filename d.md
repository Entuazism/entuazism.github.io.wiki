<!DOCTYPE html>
<html lang="ru"><head>
    <title>Лабораторная работа 1</title>
  </head>
  <body>
    <h1>Версия 4</h1>
    <p>
      В современной сети <a href="https://ru.wikipedia.org/wiki/%D0%98%D0%BD%D1%82%D0%B5%D1%80%D0%BD%D0%B5%D1%82">Интернет</a> используется IP четвёртой версии, также известный как IPv4. В протоколе<br> IP этой версии каждому узлу сети ставится в соответствие <a href="http://ru.wikipedia.org/wiki/IP-%D0%B0%D0%B4%D1%80%D0%B5%D1%81">IP</a>-адрес длиной 4 <a href="http://ru.wikipedia.org/wiki/%D0%9E%D0%BA%D1%82%D0%B5%D1%82_%28%D0%B8%D0%BD%D1%84%D0%BE%D1%80%D0%BC%D0%B0%D1%82%D0%B8%D0%BA%D0%B0%29">октета</a> (4 <a href="http://ru.wikipedia.org/wiki/%D0%91%D0%B0%D0%B9%D1%82">байта</a>). При этом <br>компьютеры в <a href="http://ru.wikipedia.org/wiki/%D0%91%D0%B5%D1%81%D0%BA%D0%BB%D0%B0%D1%81%D1%81%D0%BE%D0%B2%D0%B0%D1%8F_%D0%B0%D0%B4%D1%80%D0%B5%D1%81%D0%B0%D1%86%D0%B8%D1%8F">подсетях</a> объединяются общими начальными <a href="http://ru.wikipedia.org/wiki/%D0%91%D0%B8%D1%82">битами</a> адреса. Количество этих бит, общее <br>для данной подсети, называется <a href="http://ru.wikipedia.org/wiki/%D0%9C%D0%B0%D1%81%D0%BA%D0%B0_%D0%BF%D0%BE%D0%B4%D1%81%D0%B5%D1%82%D0%B8">маской</a> подсети (ранее использовалось деление пространства адресов по <br>классам — A, B, C; класс сети определялся диапазоном значений старшего октета и определял число <br>адресуемых узлов в данной сети, сейчас используется <a href="http://ru.wikipedia.org/wiki/%D0%91%D0%B5%D1%81%D0%BA%D0%BB%D0%B0%D1%81%D1%81%D0%BE%D0%B2%D0%B0%D1%8F_%D0%B0%D0%B4%D1%80%D0%B5%D1%81%D0%B0%D1%86%D0%B8%D1%8F">бесклассовая</a> адресация).
    </p>
    
    <h1>Пакет(датаграмма)</h1>
    
    <p>
      IP-пакет — форматированный блок <a href="http://ru.wikipedia.org/wiki/%D0%98%D0%BD%D1%84%D0%BE%D1%80%D0%BC%D0%B0%D1%86%D0%B8%D1%8F">информации</a>, передаваемый по <a href="http://ru.wikipedia.org/wiki/%D0%9A%D0%BE%D0%BC%D0%BF%D1%8C%D1%8E%D1%82%D0%B5%D1%80%D0%BD%D0%B0%D1%8F_%D1%81%D0%B5%D1%82%D1%8C">вычислительной</a> сети. Соединения <br>вычислительных сетей, которые не поддерживают пакеты, такие как традиционные соединения типа <br>«точка-точка» в телекоммуникациях, просто передают данные в виде последовательности <a href="http://ru.wikipedia.org/wiki/%D0%91%D0%B0%D0%B9%D1%82">байтов</a>, <br><a href="http://ru.wikipedia.org/wiki/%D0%A1%D0%B8%D0%BC%D0%B2%D0%BE%D0%BB">символов</a> или <a href="http://ru.wikipedia.org/wiki/%D0%91%D0%B8%D1%82">битов</a>. При использовании пакетного форматирования сеть может передавать длинные <br>сообщения более надежно и эффективно.
    </p>
    <h3>
      Версия 4 (IPv4)
    </h3>
    <div class="str">
      </div><table>
      <tbody><tr>
    <th colspan="8">0</th>
    <th colspan="8">1</th>
    <th colspan="8">2</th>
    <th colspan="8">3</th>
   </tr>
      <tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td>
      <td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td>
        <td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td>
        <td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td>
   </tr>
   <tr><td colspan="4">Версия</td><td colspan="4">IHL</td><td colspan="8"><a href="http://ru.wikipedia.org/wiki/%D0%A2%D0%B8%D0%BF_%D0%BE%D0%B1%D1%81%D0%BB%D1%83%D0%B6%D0%B8%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F">Тип обслуживания</a></td><td colspan="16">Длина пакета</td></tr>
      <tr><td colspan="16">Идентификатор</td><td colspan="3">Флаги</td><td colspan="13">Смещение фрагмента</td></tr>
      <tr><td colspan="8">Число переходов (<a href="http://ru.wikipedia.org/wiki/Time_to_live">TTL</a>)</td><td colspan="8">Протокол</td><td colspan="16">Контрольная сумма заголовка</td></tr>
      <tr><td colspan="32">IP-адрес отправителя (32 бита)</td></tr>
      <tr><td colspan="32">IP-адрес получателя (32 бита)</td></tr>
      <tr><td colspan="16">Параметры (до 320 бит)</td><td colspan="16">Данные (до 65535 байт минус заголовок)</td></tr>
   
    </tbody></table>
    
    <blockquote><p>
      &bull; Версия — для IPv4 значение поля должно быть равно 4. <br>&bull; IHL — длина заголовка IP-пакета в 32-битных словах (dword). Именно это поле указывает на
<br>начало блока данных в пакете. Минимальное корректное значение для этого поля равно 5.
<br>&bull; Идентификатор — значение, назначаемое отправителем пакета и предназначенное для
<br>определения корректной последовательности фрагментов при сборке датаграммы. Для
<br>фрагментированного пакета все фрагменты имеют одинаковый идентификатор.
<br>&bull; 3 бита флагов. Первый бит должен быть всегда равен нулю, второй бит DF (don’t fragment)
<br>определяет возможность фрагментации пакета и третий бит MF (more fragments) показывает, не
<br>является ли этот пакет последним в цепочке пакетов.
<br>&bull; Смещение фрагмента — значение, определяющее позицию фрагмента в потоке данных.
      <br>&bull; Протокол — идентификатор интернет-протокола следующего уровня (см. <a href="http://www.iana.org/assignments/protocol-numbers">IANA protocol numbers</a>
      <br>и <a href="http://tools.ietf.org/html/rfc1700">RFC 1700</a>). В IPv6 называется «Next Header».
    </p></blockquote>
  
 </body></html>