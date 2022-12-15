# JVM 管理
## 一、Java JVM記憶體介紹
```
JVM管理兩種型別的記憶體，堆和非堆。
”“在JVM中堆之外的記憶體稱為非堆記憶體(Non-heap memory)”。
Heap 就是Java程式碼可及的記憶體，是留給開發人員使用的；
Non-heap memory，JVM 本身使用的。執行期內GC不會釋放其空間。
一般的要將-Xms和-Xmx選項設定為相同，建議堆的最大值設定為可用記憶體的最大值的80%。
```
## 二、三種記憶體溢位異常介紹
```
OutOfMemoryError： Java heap space 堆溢位
記憶體溢位主要存在問題就是出現在這個情況中。當在JVM中如果98％的時間是用於GC且可用的 Heap size 不足2％的時候將丟擲此異常資訊。
OutOfMemoryError： PermGen space 非堆溢位（永久儲存區域溢位）
這種錯誤常見在web伺服器對JSP進行pre compile的時候。如果你的WEB APP下都用了大量的第三方jar, 其大小超過了jvm預設的大小(4M)那麼就會產生此錯誤資訊了。如果web app用了大量的第三方jar或者應用有太多的class檔案而恰好MaxPermSize設定較小，超出了也會導致這塊記憶體的佔用過多造成溢位，或者tomcat熱部署時侯不會清理前面載入的環境，只會將context更改為新部署的，非堆存的內容就會越來越多。
OutOfMemoryError： unable to create new native thread. 無法建立新的執行緒
這種現象比較少見，也比較奇怪，主要是和jvm與系統記憶體的比例有關。這種怪事是因為JVM已經被系統分配了大量的記憶體（比如1.5G），並且它至少要佔用可用記憶體的一半。
```
## 三、Java JVM記憶體配置
```
JVM記憶體分配設定的引數有四個
-Xmx Java Heap最大值，預設值為實體記憶體的1/4；
-Xms Java Heap初始值，Server端JVM最好將-Xms和-Xmx設為相同值，開發測試機JVM可以保留預設值；
-Xmn Java Heap Young區大小，不熟悉最好保留預設值；
-Xss 每個執行緒的Stack大小，不熟悉最好保留預設值；
-XX:PermSize：設定記憶體的永久儲存區域；
-XX:MaxPermSize：設定最大記憶體的永久儲存區域；
-XX:PermSize：設定記憶體的永久儲存區域；
-XX:NewSize：設定JVM堆的‘新生代’的預設大小；
-XX:MaxNewSize：設定JVM堆的‘新生代’的最大大小；
如何設定JVM的記憶體分配
（1）當在命令提示符下啟動並使用JVM時（只對當前執行的類Test生效）：
java -Xmx128m -Xms64m -Xmn32m -Xss16m Test
（2）當在整合開發環境下（如eclipse）啟動並使用JVM時：
a. 在eclipse根目錄下開啟eclipse.ini，預設內容為（這裡設定的是運行當前開發工具的JVM記憶體分配）： -vmargs -Xms40m -Xmx256m -vmargs表示以下為虛擬機器設定引數，可修改其中的引數值，也可新增-Xmn，-Xss，另外，eclipse.ini內還可以設定非 堆記憶體，如：-XX:PermSize=56m，-XX:MaxPermSize=128m。
b. 開啟eclipse－視窗－首選項－Java－已安裝的JRE（對在當前開發環境中執行的java程式皆生效） 編輯當前使用的JRE，在預設VM引數中輸入：-Xmx128m -Xms64m -Xmn32m –Xss16m。
c. 開啟eclipse－執行－執行－Java應用程式（只對所設定的java類生效） 選定需設定記憶體分配的類－自變數，在VM自變數中輸入：-Xmx128m -Xms64m -Xmn32m -Xss16m 注：如果在同一開發環境中同時進行了b和c設定，則b設定生效，c設定無效，如： 開發環境的設定為：-Xmx256m，而類Test的設定為：-Xmx128m -Xms64m，則執行Test時生效的設定為： -Xmx256m -Xms64m。
（3）當在伺服器環境下（如Tomcat）啟動並使用JVM時（對當前伺服器環境下所以Java程式生效）：
a. 設定環境變數： 變數名：CATALINA_OPTS 變數值：-Xmx128m -Xms64m -Xmn32m -Xss16m。
b. 開啟Tomcat根目錄下的bin資料夾，編輯catalina.bat，將其中的%CATALINA_OPTS%（共有四處）替換為：-Xmx128m -Xms64m -Xmn32m -Xss16m。
c. 若沒有catalina.bat，只有tomcat.exe,tomcat6w.exe;則可以在啟動tomcat6w.exe 後 右鍵配置–Java–java option 下面輸入：
-Xmx256m –Xms64m
也可以找到登錄檔HKEY_LOCAL_MACHINE\SOFTWARE\Apache Software Foundation\TomcatService Manager\Tomcat6\Parameters\JavaOptions原值為 -Dcatalina.home=”C:\ApacheGroup\Tomcat 6.0” -Djava.endorsed.dirs=”C:\ApacheGroup\Tomcat 6.0\common\endorsed” -Xrs 加入 -Xms300m -Xmx350m （我的是加入-Xmx350m，tomcat才能啟動，加入-Xms300m -Xmx350m反而tomcat都不能啟動）重起tomcat服務,設定生效。
檢視JVM記憶體資訊
Runtime.getRuntime().maxMemory(); //最大可用記憶體，對應-Xmx
Runtime.getRuntime().freeMemory(); //當前JVM空閒記憶體
Runtime.getRuntime().totalMemory(); //當前JVM佔用的記憶體總數，其值相當於當前JVM已使用的記憶體及freeMemory()的總和
關於maxMemory()，freeMemory()和totalMemory()：maxMemory()為JVM的最大可用記憶體，可通過-Xmx設定，預設值為實體記憶體的1/4，設定不能高於計算機實體記憶體； totalMemory()為當前JVM佔用的記憶體總數，其值相當於當前JVM已使用的記憶體及freeMemory()的總和，會隨著JVM使用記憶體的增加而增加； freeMemory()為當前JVM空閒記憶體，因為JVM只有在需要記憶體時才佔用實體記憶體使用，所以freeMemory()的值一般情況下都很小，而JVM實際可用記憶體並不等於freeMemory()，而應該等於maxMemory()-totalMemory()+freeMemory()。
四、JVM記憶體配置與GC
需要考慮的是Java提供的垃圾回收機制。JVM的堆大小決定了JVM花費在收集垃圾上的時間和頻度。收集垃圾可以接受的速度與應用有關，應該通過分析實際的垃圾收集的時間和頻率來調整。如果堆的大小很大，那麼完全垃圾收集就會很慢，但是頻度會降低。如果你把堆的大小和記憶體的需要一致，完全收集就很快，但是會更加頻繁。調整堆大小的的目的是最小化垃圾收集的時間，以在特定的時間內最大化處理客戶的請求。在基準測試的時候，為保證最好的效能，要把堆的大小設大，保證垃圾收集不在整個基準測試的過程中出現。如果系統花費很多的時間收集垃圾，請減小堆大小。一次完全的垃圾收集應該不超過 3-5 秒。如果垃圾收整合為瓶頸，那麼需要指定堆的大小，檢查垃圾收集的詳細輸出，研究垃圾收集引數對效能的影響。一般說來，你應該使用實體記憶體的 80% 作為堆大小。當增加處理器時，記得增加記憶體，因為分配可以並行進行，而垃圾收集不是並行的。
```

* 補充:
```
使用Java 8以後，關於元空間的JVM參數有兩個：-XX:MetaspaceSize=N和-XX:MaxMetaspaceSize=N，對於64位JVM來說，元空間的默認初始大小是20.75MB，默認的元空間的最大值是無限。MaxMetaspaceSize用於設置metaspace區域的最大值，這個值可以通過mxbean中的MemoryPoolBean獲取到，如果這個參數沒有設置，那麼就是通過mxbean拿到的最大值是-1，表示無窮大。
由於調整元空間的大小需要Full GC，這是非常昂貴的操作，如果應用在啟動的時候發生大量Full GC，通常都是由於永久代或元空間發生了大小調整，基於這種情況，一般建議在JVM參數中將MetaspaceSize和MaxMetaspaceSize設置成一樣的值，並設置得比初始值要大，對於8G物理內存的機器來說，一般我會將這兩個值都設置為256M（PS：讀者可以根據自己的實際情況再調整）。
```
