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

Access Calendars.
<!-- Generator: GNU source-highlight 3.1.6
by Lorenzo Bettini
http://www.lorenzobettini.it
http://www.gnu.org/software/src-highlite -->
<pre><tt><i><font color="#808080">//get list of calendars</font></i>
<b><i><font color="#000080">EK CALENDAR LIST </font></i></b><font color="#000000">(</font><font color="#0000FF">$eventCalendars</font><font color="#000000">;</font><u><font color="#993399">EK Calendar Event</font></u><font color="#000000">)</font>
<b><i><font color="#000080">EK CALENDAR LIST </font></i></b><font color="#000000">(</font><font color="#0000FF">$reminderCalendars</font><font color="#000000">;</font><u><font color="#993399">EK Calendar Reminder</font></u><font color="#000000">)</font>
<i><font color="#808080">//need to attach calendar to source</font></i>
<b><font color="#009900">ARRAY TEXT</font></b><font color="#000000">(</font><font color="#0000FF">$sources</font><font color="#000000">;</font><font color="#000000">0</font><font color="#000000">)</font>
<b><i><font color="#000080">EK SOURCE LIST </font></i></b><font color="#000000">(</font><font color="#0000FF">$sources</font><font color="#000000">)</font>
<b><font color="#009900">For</font></b> <font color="#000000">(</font><font color="#0000FF">$i</font><font color="#000000">;</font><font color="#000000">1</font><font color="#000000">;</font><b><font color="#009900">Size of array</font></b><font color="#000000">(</font><font color="#0000FF">$sources</font><font color="#000000">))</font>
  <i><font color="#808080">//some sources don't accept creation of calendars</font></i>
  <font color="#0000FF">$success</font><font color="#000000">:=</font><b><i><font color="#000080">EK SOURCE Get type </font></i></b><font color="#000000">(</font><font color="#0000FF">$sources</font><font color="#000000">{</font><font color="#0000FF">$i</font><font color="#000000">};</font><font color="#0000FF">$type</font><font color="#000000">)</font>
  <b><font color="#009900">If</font></b> <font color="#000000">(</font><font color="#0000FF">$type</font><font color="#000000">=</font><b><i><font color="#000080">EK Source Local</font></i></b><font color="#000000">)</font>
    <font color="#0000FF">$calendar</font><font color="#000000">:=</font><b><i><font color="#000080">EK CALENDAR Create </font></i></b><font color="#000000">(</font><font color="#0000FF">$sources</font><font color="#000000">{</font><font color="#0000FF">$i</font><font color="#000000">};</font><u><font color="#993399">EK Calendar Event</font></u><font color="#000000">)</font>
    <font color="#0000FF">$success</font><font color="#000000">:=</font><b><i><font color="#000080">EK CALENDAR Set title </font></i></b><font color="#000000">(</font><font color="#0000FF">$calendar</font><font color="#000000">;</font><font color="#000000">"new calendar"</font><font color="#000000">)</font>
    <i><font color="#808080">//deprecated; no need to call save, each call above has intrinsic save</font></i>
    <font color="#0000FF">$success</font><font color="#000000">:=</font><b><i><font color="#000080">EK CALENDAR Save </font></i></b><font color="#000000">(</font><font color="#0000FF">$calendar</font><font color="#000000">)</font>
    <i><font color="#808080">//...but you do need to commit for the reminder to stick</font></i>
    <b><font color="#009900">ASSERT</font></b><font color="#000000">(</font><font color="#000000">1</font><font color="#000000">=</font><b><i><font color="#000080">EK STORE Commit </font></i></b><font color="#000000">;</font><font color="#000000">"commit failed"</font><font color="#000000">)</font>
   <b><font color="#009900">End if</font></b> 
 <b><font color="#009900">End for</font></b> 
</tt></pre>

Access Events.

Take care when moving around an event. The start date must be before the end date at all times, so to move an event forward you set the end date first, whereas to move an event backwards you set the start date first.

**Note**: Changes are now committed immediately.

```
  //defaultCalendarForNewEvents if none specified
  //by default, the start date and end date are set to now
$event:=EK EVENT Create   //also commit

$success:=EK ITEM Set title ($event;"new event")  //save and commit
$success:=EK ITEM Get title ($event;$title)
$success:=EK EVENT Remove ($event)  //remove and commit
$success:=EK ITEM Get title ($event;$title)  //the event no longer exists
```

### Old Example

<!-- Generator: GNU source-highlight 3.1.6
by Lorenzo Bettini
http://www.lorenzobettini.it
http://www.gnu.org/software/src-highlite -->
<pre><tt><i><font color="#808080">//create an event</font></i>
<font color="#0000FF">$success</font><font color="#000000">:=</font><b><i><font color="#000080">EK CALENDAR Get default </font></i></b><font color="#000000">(</font><u><font color="#993399">EK Calendar Event</font></u><font color="#000000">;</font><font color="#0000FF">$calendar</font><font color="#000000">)</font>
<i><font color="#808080">//by default, the start date and end date are set to now</font></i>
<font color="#0000FF">$event</font><font color="#000000">:=</font><b><i><font color="#000080">EK EVENT Create </font></i></b><font color="#000000">(</font><font color="#0000FF">$calendar</font><font color="#000000">)</font>
<i><font color="#808080">//use any of the ITEM theme commands to set common properties</font></i>
<font color="#0000FF">$success</font><font color="#000000">:=</font><b><i><font color="#000080">EK ITEM Set title </font></i></b><font color="#000000">(</font><font color="#0000FF">$event</font><font color="#000000">;</font><font color="#000000">"new event"</font><font color="#000000">)</font>
<i><font color="#808080">//use any of the EVENT theme commands to set event-specific properties</font></i>
<font color="#0000FF">$success</font><font color="#000000">:=</font><b><i><font color="#000080">EK EVENT Set end date </font></i></b><font color="#000000">(</font><font color="#0000FF">$event</font><font color="#000000">;</font><b><font color="#009900">Add to date</font></b><font color="#000000">(</font><b><font color="#009900">Current date</font></b><font color="#000000">;</font><font color="#000000">0</font><font color="#000000">;</font><font color="#000000">0</font><font color="#000000">;</font><font color="#000000">1</font><font color="#000000">);</font><b><font color="#009900">Current time</font></b><font color="#000000">)</font>
<i><font color="#808080">//deprecated; no need to call save, each call above has intrinsic save</font></i>
<font color="#0000FF">$success</font><font color="#000000">:=</font><b><i><font color="#000080">EK EVENT Save </font></i></b><font color="#000000">(</font><font color="#0000FF">$event</font><font color="#000000">)</font>

<i><font color="#808080">//...but you do need to commit for the event to stick</font></i>
<b><font color="#009900">ASSERT</font></b><font color="#000000">(</font><font color="#000000">1</font><font color="#000000">=</font><b><i><font color="#000080">EK STORE Commit </font></i></b><font color="#000000">;</font><font color="#000000">"commit failed"</font><font color="#000000">)</font>
</tt></pre>

Access Reminders.
<!-- Generator: GNU source-highlight 3.1.6
by Lorenzo Bettini
http://www.lorenzobettini.it
http://www.gnu.org/software/src-highlite -->
<pre><tt><i><font color="#808080">//create a reminder</font></i>
<font color="#0000FF">$success</font><font color="#000000">:=</font><b><i><font color="#000080">EK CALENDAR Get default </font></i></b><font color="#000000">(</font><u><font color="#993399">EK Calendar Reminder</font></u><font color="#000000">;</font><font color="#0000FF">$calendar</font><font color="#000000">)</font>
<i><font color="#808080">//by default no dates are set</font></i>
<font color="#0000FF">$reminder</font><font color="#000000">:=</font><b><i><font color="#000080">EK REMINDER Create </font></i></b><font color="#000000">(</font><font color="#0000FF">$calendar</font><font color="#000000">)</font>
<i><font color="#808080">//use any of the ITEM theme commands to set common properties</font></i>
<font color="#0000FF">$success</font><font color="#000000">:=</font><b><i><font color="#000080">EK ITEM Set title </font></i></b><font color="#000000">(</font><font color="#0000FF">$reminder</font><font color="#000000">;</font><font color="#000000">"new reminder"</font><font color="#000000">)</font>
<i><font color="#808080">//use any of the REMINDER theme commands to set reminder-specific properties</font></i>
<font color="#0000FF">$success</font><font color="#000000">:=</font><b><i><font color="#000080">EK REMINDER Set due date </font></i></b><font color="#000000">(</font><font color="#0000FF">$reminder</font><font color="#000000">;</font><b><font color="#009900">Add to date</font></b><font color="#000000">(</font><b><font color="#009900">Current date</font></b><font color="#000000">;</font><font color="#000000">0</font><font color="#000000">;</font><font color="#000000">0</font><font color="#000000">;</font><font color="#000000">1</font><font color="#000000">);</font><b><font color="#009900">Current time</font></b><font color="#000000">)</font>
<i><font color="#808080">//deprecated; no need to call save, each call above has intrinsic save</font></i>
<font color="#0000FF">$success</font><font color="#000000">:=</font><b><i><font color="#000080">EK REMINDER Save </font></i></b><font color="#000000">(</font><font color="#0000FF">$reminder</font><font color="#000000">)</font>

<i><font color="#808080">//...but you do need to commit for the reminder to stick</font></i>
<b><font color="#009900">ASSERT</font></b><font color="#000000">(</font><font color="#000000">1</font><font color="#000000">=</font><b><i><font color="#000080">EK STORE Commit </font></i></b><font color="#000000">;</font><font color="#000000">"commit failed"</font><font color="#000000">)</font>
</tt></pre>
