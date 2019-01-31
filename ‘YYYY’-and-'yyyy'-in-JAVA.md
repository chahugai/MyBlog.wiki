<p><code>YYYY</code>和<code>yyyy</code>这两个formats主要在格式化日期中应用在<strong><code>SimpleDateFormat</code></strong>类中，此时就需要了解一下这两个知识点的作用。。。。</p>
<h3><a href="https://docs.oracle.com/javase/8/docs/api/java/text/SimpleDateFormat.html" title="SimpleDateFormat" target="_blank">SimpleDateFormat</a></h3>
<p>将日期转化为指定格式并输出</p>
<h3><a href="https://docs.oracle.com/javase/8/docs/api/java/text/SimpleDateFormat.html" title="formats" target="_blank">formats</a></h3>
<p>作为SimpleDateFormat类对象的参数，用来指定输出格式</p>
<hr>
<p>根据JDK的文档描述，<code>Y</code>指的是<strong>Week year</strong>，而<code>y</code>指的是<strong>year</strong>，而year和week year指计算年的一个标准：  <br>
		year是具体的年份，可以理解为以一天为单位；  <br>
		week year是以周为单位，在java中规定以周四为判定界限 </p>
<p><a href="https://docs.oracle.com/javase/7/docs/api/java/text/SimpleDateFormat.html" title="资料" target="_blank">资料</a>中也明确写道：</p>
<pre><code>Week number according to the ISO-8601 standard, weeks starting on Monday. The first week of the year is the week that contains that year's first Thursday (='First 4-day week'). The highest week number in a year is either 52 or 53.
</code></pre>

<p>示例代码：</p>
<pre><code>import java.text.DateFormat;
import java.text.SimpleDateFormat;
import java.util.Calendar;
import java.util.Date;

public class Test {
public static void main(String[] args) {
    Calendar calendar = Calendar.getInstance();
    // 2014-12-31
    calendar.set(2014, Calendar.DECEMBER, 31);
    Date strDate1 = calendar.getTime();
    // 2015-01-01
    calendar.set(2015, Calendar.JANUARY, 1);
    Date strDate2 = calendar.getTime();
    // 大写YYYY
    DateFormat formatUpperCase = new SimpleDateFormat("YYYY/MM/dd");
    System.out.println("2014-12-31 to YYYY/MM/dd: " + formatUpperCase.format(strDate1));
    System.out.println("2015-01-01 to YYYY/MM/dd: " + formatUpperCase.format(strDate2));
    // 小写YYYY
    DateFormat formatLowerCase = new SimpleDateFormat("yyyy/MM/dd");
    System.out.println("2014-12-31 to yyyy/MM/dd: " + formatLowerCase.format(strDate1));
    System.out.println("2015-01-01 to yyyy/MM/dd: " + formatLowerCase.format(strDate2));
    }
}
</code></pre>

<p>执行结果：</p>
<pre><code>2014-12-31 to YYYY/MM/dd: 2015/12/31
2015-01-01 to YYYY/MM/dd: 2015/01/01
2014-12-31 to yyyy/MM/dd: 2014/12/31
2015-01-01 to yyyy/MM/dd: 2015/01/01</code></pre>