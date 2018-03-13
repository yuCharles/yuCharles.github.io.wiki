一、Android基础
1. 四大组件：Activity与Fragment生命周期、Activity启动过程与启动模式、ActivityThread相关、IntentFilter匹配规则、Service启动与绑定过程、BroadcastReceiver注册、发送与接收过程、IntentService（http://blog.csdn.net/singwhatiwanna/article/details/18154335、https://www.jianshu.com/p/1b3f829810a1、https://www.jianshu.com/p/c39203884209、https://www.jianshu.com/p/e7b6fa788ae6、http://blog.csdn.net/mynameishuangshuai/article/details/51491074）（https://www.jianshu.com/p/f348f6d7fe59、http://codemx.cn/2017/12/25/AndroidOS007-Broadcast2/、https://www.jianshu.com/p/a2f826064e29、https://www.jianshu.com/p/c97688eb5056）
2. Fragment源码（https://www.jianshu.com/p/47d20351b1ac）
3. Android应用初始化创建过程
4. IPC机制：多进程、进程间通信方式、序列化、Binder、AIDL、Socket（http://weishu.me/2016/01/12/binder-index-for-newer/、https://www.jianshu.com/p/6f55ffb6d0ff、http://blog.csdn.net/carson_ho/article/details/73560642、https://juejin.im/entry/589537b82f301e006904eb3e、http://allenwu.itscoder.com/aidl-binder、http://qiangbo.space/2017-01-15/AndroidAnatomy_Binder_Driver/#id-%E5%86%85%E5%AD%98%E6%98%A0%E5%B0%84mmap）
5. View事件体系：事件分发、滑动冲突、MotionEvent、GestureDetector、Scroller（http://allenfeng.com/2017/02/22/android-touch-event-transfer-mechanism/、）
6. View工作原理：measure、layout、draw，自定义View（https://www.jianshu.com/p/5a71014e7b1b）
7. Android动画：View动画、属性动画（ObjectAnimator、ValueAnimator）、插值器
8. Window与WindowManager：添加、删除和更新，Activity/Dialog/Toast创建过程（https://www.jianshu.com/p/40a9c93b5a8d、http://blog.csdn.net/yhaolpz/article/details/68936932）
9. Android消息机制：ThreadLocal、Looper、Handler、MessageQueue（https://www.jianshu.com/p/36a978b6cacc、http://wangkuiwu.github.io/2014/08/26/MessageQueue/）
10. Android多线程：线程间通信、AsyncTask原理、ThreadPoolExecutor、synchronized、volatile、wait、notify、lock等，ReentrantLock、ReentrantReadWriteLock等（https://www.jianshu.com/p/114faf68dadf、http://www.rogerblog.cn/2016/12/12/ThreadSyn/、http://blog.csdn.net/vernonzheng/article/details/8288251、https://www.jianshu.com/p/155260c8af6c、https://github.com/Mr-YangCheng/ForAndroidInterview/blob/master/java/%5BJava%5D%20%E7%BA%BF%E7%A8%8B%E5%90%8C%E6%AD%A5%E7%9A%84%E6%96%B9%E6%B3%95%EF%BC%9Asychronized%E3%80%81lock%E3%80%81reentrantLock%E5%88%86%E6%9E%90.md、https://www.jianshu.com/p/d8eeb31bee5c、https://www.jianshu.com/p/4e54802c965f、http://blog.csdn.net/fuyuwei2015/article/details/72597192、https://www.jianshu.com/p/ab836f5e501e）
11. Android进程优先级与进程保活（https://www.jianshu.com/p/6201dc3a447a、https://www.jianshu.com/p/14dc237d058b、https://www.jianshu.com/p/b16631a2fe3c、https://segmentfault.com/a/1190000006251859、https://www.jianshu.com/p/1da4541b70ad）
12. JNI/NDK编程：开发流程与双向调用流程（https://juejin.im/post/58dedf5a8d6d810061454e7b、http://blog.csdn.net/koozxcv/article/details/50790758）
13. ListView与RecyclerView使用与优化（http://blog.csdn.net/lmj623565791/article/details/45059587、https://juejin.im/entry/5819968bda2f60005dda6a2d、https://www.kymjs.com/code/2016/07/10/01/）
14. 数据库sqlite相关
15. Android后台定时任务
16. Android编译流程（aapt、compile、proguard、dex、signer、align）（https://www.jianshu.com/p/f7f0a712ddfe、http://zzqhost.com/2017/06/17/Android%E7%AD%BE%E5%90%8D%E5%8E%9F%E7%90%86%E5%89%96%E6%9E%90/、http://blog.csdn.net/jiangwei0910410003/article/details/50402000、http://www.10tiao.com/html/223/201704/2651232457/1.html）
17. multidex相关（https://juejin.im/entry/5705b2712e958a0057a5f735、http://www.jcodecraeer.com/a/anzhuokaifa/androidkaifa/2015/1223/3796.html、https://www.jianshu.com/p/389911e2cdfb）
18. Android类加载过程（DexClassLoader、PathClassLoader）（https://www.jianshu.com/p/a620e368389a、http://gityuan.com/2017/03/19/android-classloader/、https://jaeger.itscoder.com/android/2016/08/27/android-classloader.html）
19. SurfaceFlinger与GUI系统（https://zhuanlan.zhihu.com/p/27344882、https://www.jianshu.com/p/0a12a85809df）
20. Android Framework层
21. Android Hook技术（http://weishu.me/archives/page/2/、https://www.jianshu.com/p/4f6d20076922）
22. Android Bitmap操作
23. ART与Dalvik（http://www.mywiki.cn/hovercool/index.php/ART%E5%92%8CDalvik）

二、Java基础
1. Java集合类：ArrayList、LinkedList、Vector、Map、Collection、Set、HashSet、HashMap、LinkedHashMap、Hashtable、SparseArray等，以及源码实现（https://www.jianshu.com/p/50e19038e361、http://extremej.itscoder.com/sparsearray_source_analyse/）
2. Object公用方法，equals、==、toString、hashCode（http://www.cnblogs.com/Qian123/p/5703507.html）
3. try、catch、finally，以及对性能影响（http://abc08010051.iteye.com/blog/2154981）
4. 面向对象的特点与含义，多态的含义与实现，接口与抽象类
5. Java并发与线程池，多线程同步，生产者/消费者模式的实现
6. Java反射与动态代理的实现（https://www.ziwenxie.site/2017/03/22/java-reflection/、https://www.jianshu.com/p/2315dda64ad2、https://www.jianshu.com/p/6f6bb2f0ece9、http://blog.csdn.net/luanlouis/article/details/24589193）
7. Java泛型（https://www.jianshu.com/p/95f349258afb、http://hinylover.space/2016/06/25/relearn-java-generic-1/、http://hinylover.space/2016/07/03/relearn-java-generic-2/）
8. Java内存模型与垃圾回收算法（https://segmentfault.com/a/1190000002579346、https://www.jianshu.com/p/1579aafac60b、http://www.importnew.com/20086.html、http://blog.csdn.net/justloveyou_/article/details/71216049、https://www.jianshu.com/p/778dd3848196）
9. Java类文件结构，早期优化，后期优化
10. Java常用设计模式（https://gof.quanke.name/%E8%AE%BE%E8%AE%A1%E6%A8%A1%E5%BC%8F%E6%A6%82%E8%BF%B0.html）
11. Java构造器、初始化顺序
12. dex文件结构
13. 线程死锁的形成与解决（https://www.ibm.com/developerworks/cn/java/j-lo-deadlock/index.html）
14. Java四种引用
15. Java原子数据类型（http://wanglizhi.github.io/2016/08/05/Java-Concurrency/）
16. concurrent包内的同步相关（http://www.cnblogs.com/ITtangtang/p/3948786.html、https://www.jianshu.com/p/d10256f0ebea）
17. 生产者消费者实现（https://www.jianshu.com/p/9f6b7fb891dd）

三、综合技术
1. OOM与ANR解决方案
2. gradle使用与gradle插件（http://blog.csdn.net/eclipsexys/article/details/50973205）
3. Android性能优化：原理、工具使用与实践
4. Android常见框架，Fresco、EventBus源码实现（http://blog.csdn.net/u010687392/article/details/50266633、https://www.jianshu.com/p/c6c828fc22e0）
5. 网络框架OkHttp与Retrofit（https://blog.codeest.moe/2017/05/20/android-okhttp/、http://w4lle.com/2016/12/06/OkHttp/index.html、https://www.jianshu.com/p/92a61357164b、http://blog.qiji.tech/archives/2267）
6. 热修复（http://blog.csdn.net/lmj623565791/article/details/49883661、https://mp.weixin.qq.com/s?__biz=MzI1MTA1MzM2Nw==&mid=400118620&idx=1&sn=b4fdd5055731290eef12ad0d17f39d4a&scene=1&srcid=1106Imu9ZgwybID13e7y2nEi#wechat_redirect、http://www.infoq.com/cn/articles/Android-hot-fix、http://w4lle.com/2016/12/16/tinker/index.html）
7. Android应用框架与设计模式，MVP，MVVM，DataBinding
8. RxJava（http://gank.io/post/560e15be2dca930e00da1083）
9. Android插件化实现原理（https://juejin.im/entry/59decdf36fb9a0451c39621b、http://weishu.me/archives/page/2/）
10. Android组件化实现原理（http://baronzhang.com/blog/Framework/Android-%E6%A8%A1%E5%9D%97%E5%8C%96%E6%8E%A2%E7%B4%A2%E4%B8%8E%E5%AE%9E%E8%B7%B5/、https://juejin.im/entry/58d48a3ca22b9d00645378a7、https://juejin.im/user/5a0af10c6fb9a045186a423f/posts）
11. Android推送实现、长连接
12. ReactNative原理与接入、动态更新
13. 外卖App架构、分层
14. 外卖统计平台（PPT）
15. WebSDK与离线化设计与实现（PPT）
16. Android7.0，8.0新技术（https://sspai.com/post/40322、http://blog.csdn.net/android_cmos/article/details/52625025）
17. Https与HttpDNS原理实现（https://cloud.tencent.com/developer/article/1005073、http://blog.csdn.net/clh604/article/details/22179907、http://honglu.me/2016/01/13/HTTPS%E8%AF%A6%E8%A7%A3/）
18. Android注解、依赖注入技术
19. git使用
20. Android包大小缩减（PPT）
21. Android动画原理，信号同步，插值器
22. ANR源码
23. Android官网architecture，组件、架构
24. Kotlin
25. lru算法（https://www.jianshu.com/p/b49a111147ee、http://blog.jrwang.me/2016/java-collections-linkedhashmap/）
26. AOP技术（https://www.jianshu.com/p/417589a561da、http://www.10tiao.com/html/227/201709/2650241354/1.html、https://juejin.im/entry/59776f2bf265da6c4741db2b）
27. 内存泄露与LeakCanary（https://www.jianshu.com/p/3f1a1cc1e964、http://gudong.name/2017/05/15/leakcanary-theory.html）
28. Native Crash（https://zhuanlan.zhihu.com/p/27834417）

四、数据结构与算法
1. 九大排序算法实现与对比（https://itimetraveler.github.io/2017/07/18/%E5%85%AB%E5%A4%A7%E6%8E%92%E5%BA%8F%E7%AE%97%E6%B3%95%E6%80%BB%E7%BB%93%E4%B8%8Ejava%E5%AE%9E%E7%8E%B0/、http://blog.csdn.net/qy1387/article/details/7752973）
2. 二分查找
3. 二叉树三种遍历、哈夫曼树与哈夫曼编码（http://blog.csdn.net/fightforyourdream/article/details/16843303）
4. 链表相关（http://www.cnblogs.com/smyhvae/p/4782595.html）
5. hash表与hash冲突的解决
6. 字符串操作
7. 队列与栈
8. B-树、B树、B=树、红黑树
9. 斐波那契数列
10. 其他各种算法题（http://gitbook.cn/books/59f6a752d97c2122653a169e/index.html、https://www.gitbook.com/book/soulmachine/algorithm-essentials/details）

五、Http与网络通信
1. 网络通信分层模型
2. TCP与UDP区别与使用方式、场景
3. TCP三次握手、四次挥手（https://github.com/jawil/blog/issues/14）
4. TCP拥塞控制、流量控制、滑动窗口
5. Http报文格式、Cookie机制、缓存、Header等
6. IP地址、ARP、RARP、ICMP协议、路由选择算法
7. http2.0，SPDY
8. http报文结构与header
