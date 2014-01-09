Access Sources.
<!-- Generator: GNU source-highlight 3.1.6
by Lorenzo Bettini
http://www.lorenzobettini.it
http://www.gnu.org/software/src-highlite -->
<pre><tt><b><font color="#009900">ARRAY TEXT</font></b><font color="#000000">(</font><font color="#0000FF">$sources</font><font color="#000000">;</font><font color="#000000">0</font><font color="#000000">)</font>
<b><i><font color="#000080">EK SOURCE LIST </font></i></b><font color="#000000">(</font><font color="#0000FF">$sources</font><font color="#000000">)</font>

<b><font color="#009900">For</font></b> <font color="#000000">(</font><font color="#0000FF">$i</font><font color="#000000">;</font><font color="#000000">1</font><font color="#000000">;</font><b><font color="#009900">Size of array</font></b><font color="#000000">(</font><font color="#0000FF">$sources</font><font color="#000000">))</font>
  <font color="#0000FF">$success</font><font color="#000000">:=</font><b><i><font color="#000080">EK SOURCE Get title </font></i></b><font color="#000000">(</font><font color="#0000FF">$sources</font><font color="#000000">{</font><font color="#0000FF">$i</font><font color="#000000">};</font><font color="#0000FF">$title</font><font color="#000000">)</font>
  <font color="#0000FF">$success</font><font color="#000000">:=</font><b><i><font color="#000080">EK SOURCE Get type </font></i></b><font color="#000000">(</font><font color="#0000FF">$sources</font><font color="#000000">{</font><font color="#0000FF">$i</font><font color="#000000">};</font><font color="#0000FF">$type</font><font color="#000000">)</font>
  <b><font color="#009900">If</font></b> <font color="#000000">(</font><b><font color="#009900">False</font></b><font color="#000000">)</font>
    <i><font color="#808080">//type can be one of the following;</font></i>
    <b><font color="#009900">Case of</font></b> 
      <font color="#000000">:</font> <font color="#000000">(</font><font color="#0000FF">$type</font><font color="#000000">=</font><u><font color="#993399">EK Source Subscribed</font></u><font color="#000000">)</font>
      <font color="#000000">:</font> <font color="#000000">(</font><font color="#0000FF">$type</font><font color="#000000">=</font><u><font color="#993399">EK Source Birthdays</font></u><font color="#000000">)</font>
      <font color="#000000">:</font> <font color="#000000">(</font><font color="#0000FF">$type</font><font color="#000000">=</font><u><font color="#993399">EK Source MobileMe</font></u><font color="#000000">)</font>
      <font color="#000000">:</font> <font color="#000000">(</font><font color="#0000FF">$type</font><font color="#000000">=</font><u><font color="#993399">EK Source CalDAV or iCloud</font></u><font color="#000000">)</font>
      <font color="#000000">:</font> <font color="#000000">(</font><font color="#0000FF">$type</font><font color="#000000">=</font><u><font color="#993399">EK Source Local</font></u><font color="#000000">)</font>
      <font color="#000000">:</font> <font color="#000000">(</font><font color="#0000FF">$type</font><font color="#000000">=</font><u><font color="#993399">EK Source Exchange</font></u><font color="#000000">)</font>
     <b><font color="#009900">End case</font></b> 
   <b><font color="#009900">End if</font></b> 
  <font color="#0000FF">$success</font><font color="#000000">:=</font><b><i><font color="#000080">EK SOURCE Calendar list </font></i></b><font color="#000000">(</font><font color="#0000FF">$sources</font><font color="#000000">{</font><font color="#0000FF">$i</font><font color="#000000">};</font><font color="#0000FF">$eventCalendars</font><font color="#000000">;</font><u><font color="#993399">EK Calendar Event</font></u><font color="#000000">)</font>
  <font color="#0000FF">$success</font><font color="#000000">:=</font><b><i><font color="#000080">EK SOURCE Calendar list </font></i></b><font color="#000000">(</font><font color="#0000FF">$sources</font><font color="#000000">{</font><font color="#0000FF">$i</font><font color="#000000">};</font><font color="#0000FF">$reminderCalendars</font><font color="#000000">;</font><u><font color="#993399">EK Calendar Reminder</font></u><font color="#000000">)</font>
 <b><font color="#009900">End for</font></b> 
</tt></pre>
