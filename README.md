Last updated: 2026-12-07

# مكتبة rltest للغة APL

مكتبة RLTest للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `RLTest`.

## التثبيت

```
عمار مكتبة تحميل rltest
```

أو من داخل مشروعك:

```apl
استورد RLTest
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `RLTest`، فلازم تكون متسطبة:

```
pip install RLTest
```

## الكلمات اللي بتضيفها

**285 عنصراً عربياً** (الدوال: 269، الثوابت: 16).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `RL_تيست_ديبوجيرس_CGDB` | `RLTest.debuggers.CGDB` | دالة |
| `RL_تيست_ديبوجيرس_CGDB_جينيرات_كوماند` | `RLTest.debuggers.CGDB.generate_command` | دالة |
| `RL_تيست_ديبوجيرس_GDB` | `RLTest.debuggers.GDB` | دالة |
| `RL_تيست_ديبوجيرس_GDB_جينيرات_كوماند` | `RLTest.debuggers.GDB.generate_command` | دالة |
| `RL_تيست_ديبوجيرس_LLDB` | `RLTest.debuggers.LLDB` | دالة |
| `RL_تيست_ديبوجيرس_LLDB_جينيرات_كوماند` | `RLTest.debuggers.LLDB.generate_command` | دالة |
| `RL_تيست_ديبوجيرس_جينيريك_ينتيراكتيف_ديبوجير` | `RLTest.debuggers.GenericInteractiveDebugger` | دالة |
| `RL_تيست_ديبوجيرس_جينيريك_ينتيراكتيف_ديبوجير_جينيرات_كوماند` | `RLTest.debuggers.GenericInteractiveDebugger.generate_command` | دالة |
| `RL_تيست_ديبوجيرس_ضبط_ينتيراكتيف_ديبوجير` | `RLTest.debuggers.set_interactive_debugger` | دالة |
| `RL_تيست_ديبوجيرس_فالجريند` | `RLTest.debuggers.Valgrind` | دالة |
| `RL_تيست_ديبوجيرس_فالجريند_جينيرات_كوماند` | `RLTest.debuggers.Valgrind.generate_command` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف` | `RLTest.redis_std.StandardEnv` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف_إنشاء_كمد_OS_ينف` | `RLTest.redis_std.StandardEnv.createCmdOSEnv` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف_إنشاء_كمد_ارجس` | `RLTest.redis_std.StandardEnv.createCmdArgs` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف_إيقاف_ينف` | `RLTest.redis_std.StandardEnv.stopEnv` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف_إيقاف_ينف_ويث_سيج_فاولت` | `RLTest.redis_std.StandardEnv.stopEnvWithSegFault` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف_انتظار_فور_ريديس_إلى_بدء` | `RLTest.redis_std.StandardEnv.waitForRedisToStart` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف_بدء_ينف` | `RLTest.redis_std.StandardEnv.startEnv` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف_برودكاست` | `RLTest.redis_std.StandardEnv.broadcast` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف_برينت_ينف_بيانات` | `RLTest.redis_std.StandardEnv.printEnvData` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف_تشيك_يكسيت_كود` | `RLTest.redis_std.StandardEnv.checkExitCode` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف_جلب_OSS_ماستير_نوديس_كونيكتيون_قائمة` | `RLTest.redis_std.StandardEnv.getOSSMasterNodesConnectionList` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف_جلب_TLSCA_سيرت_ملف` | `RLTest.redis_std.StandardEnv.getTLSCACertFile` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف_جلب_TLS_سيرت_ملف` | `RLTest.redis_std.StandardEnv.getTLSCertFile` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف_جلب_TLS_مفتاح_ملف` | `RLTest.redis_std.StandardEnv.getTLSKeyFile` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف_جلب_باسورد` | `RLTest.redis_std.StandardEnv.getPassword` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف_جلب_بورت` | `RLTest.redis_std.StandardEnv.getPort` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف_جلب_بيد` | `RLTest.redis_std.StandardEnv.getPid` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف_جلب_سلاف_كونيكتيون` | `RLTest.redis_std.StandardEnv.getSlaveConnection` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف_جلب_سيرفير_يد` | `RLTest.redis_std.StandardEnv.getServerId` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف_جلب_كونيكتيون` | `RLTest.redis_std.StandardEnv.getConnection` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف_جلب_كونيكتيون_حسب_مفتاح` | `RLTest.redis_std.StandardEnv.getConnectionByKey` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف_جلب_ماستير_بورت` | `RLTest.redis_std.StandardEnv.getMasterPort` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف_جلب_ماستير_نوديس_قائمة` | `RLTest.redis_std.StandardEnv.getMasterNodesList` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف_جلب_ونيكس_مسار` | `RLTest.redis_std.StandardEnv.getUnixPath` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف_جلب_ينفورماتيون_بعد_ديسبوس` | `RLTest.redis_std.StandardEnv.getInformationAfterDispose` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف_جلب_ينفورماتيون_قبل_ديسبوس` | `RLTest.redis_std.StandardEnv.getInformationBeforeDispose` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف_ضبط_تيرمينات_ريتريس` | `RLTest.redis_std.StandardEnv.setTerminateRetries` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف_فرّغ_اند_ريلود` | `RLTest.redis_std.StandardEnv.dumpAndReload` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف_فلوش` | `RLTest.redis_std.StandardEnv.flush` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف_فيربوس_اناليس_سيرفير_سجل` | `RLTest.redis_std.StandardEnv.verbose_analyse_server_log` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف_مفاتيح` | `RLTest.redis_std.StandardEnv.keys` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف_هل_TLS` | `RLTest.redis_std.StandardEnv.isTLS` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف_هل_تكب` | `RLTest.redis_std.StandardEnv.isTcp` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف_هل_هيلثي` | `RLTest.redis_std.StandardEnv.isHealthy` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف_هل_وب` | `RLTest.redis_std.StandardEnv.isUp` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف_هل_ونيكس_سوكيت` | `RLTest.redis_std.StandardEnv.isUnixSocket` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف_همسيت` | `RLTest.redis_std.StandardEnv.hmset` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف_يكسيستس` | `RLTest.redis_std.StandardEnv.exists` | دالة |
| `RL_تيست_ريديس_ستد_ستاندارد_ينف_يملك_شوتدون_فيلور` | `RLTest.redis_std.StandardEnv.hasShutdownFailure` | دالة |
| `RL_تيست_ريديس_كلوستير_كلوستير_ينف` | `RLTest.redis_cluster.ClusterEnv` | دالة |
| `RL_تيست_ريديس_كلوستير_كلوستير_ينف_أضف_شارد_إلى_كلوستير` | `RLTest.redis_cluster.ClusterEnv.addShardToCluster` | دالة |
| `RL_تيست_ريديس_كلوستير_كلوستير_ينف_إيقاف_ينف` | `RLTest.redis_cluster.ClusterEnv.stopEnv` | دالة |
| `RL_تيست_ريديس_كلوستير_كلوستير_ينف_إيقاف_ينف_ويث_سيج_فاولت` | `RLTest.redis_cluster.ClusterEnv.stopEnvWithSegFault` | دالة |
| `RL_تيست_ريديس_كلوستير_كلوستير_ينف_انتظار_كلوستير` | `RLTest.redis_cluster.ClusterEnv.waitCluster` | دالة |
| `RL_تيست_ريديس_كلوستير_كلوستير_ينف_بدء_ينف` | `RLTest.redis_cluster.ClusterEnv.startEnv` | دالة |
| `RL_تيست_ريديس_كلوستير_كلوستير_ينف_برودكاست` | `RLTest.redis_cluster.ClusterEnv.broadcast` | دالة |
| `RL_تيست_ريديس_كلوستير_كلوستير_ينف_برينت_ينف_بيانات` | `RLTest.redis_cluster.ClusterEnv.printEnvData` | دالة |
| `RL_تيست_ريديس_كلوستير_كلوستير_ينف_تشيك_يكسيت_كود` | `RLTest.redis_cluster.ClusterEnv.checkExitCode` | دالة |
| `RL_تيست_ريديس_كلوستير_كلوستير_ينف_جلب_OSS_ماستير_نوديس_كونيكتيون_قائمة` | `RLTest.redis_cluster.ClusterEnv.getOSSMasterNodesConnectionList` | دالة |
| `RL_تيست_ريديس_كلوستير_كلوستير_ينف_جلب_سلاف_كونيكتيون` | `RLTest.redis_cluster.ClusterEnv.getSlaveConnection` | دالة |
| `RL_تيست_ريديس_كلوستير_كلوستير_ينف_جلب_كلوستير_كونيكتيون` | `RLTest.redis_cluster.ClusterEnv.getClusterConnection` | دالة |
| `RL_تيست_ريديس_كلوستير_كلوستير_ينف_جلب_كونيكتيون` | `RLTest.redis_cluster.ClusterEnv.getConnection` | دالة |
| `RL_تيست_ريديس_كلوستير_كلوستير_ينف_جلب_كونيكتيون_حسب_مفتاح` | `RLTest.redis_cluster.ClusterEnv.getConnectionByKey` | دالة |
| `RL_تيست_ريديس_كلوستير_كلوستير_ينف_جلب_ماستير_نوديس_قائمة` | `RLTest.redis_cluster.ClusterEnv.getMasterNodesList` | دالة |
| `RL_تيست_ريديس_كلوستير_كلوستير_ينف_جلب_ينفورماتيون_بعد_ديسبوس` | `RLTest.redis_cluster.ClusterEnv.getInformationAfterDispose` | دالة |
| `RL_تيست_ريديس_كلوستير_كلوستير_ينف_جلب_ينفورماتيون_قبل_ديسبوس` | `RLTest.redis_cluster.ClusterEnv.getInformationBeforeDispose` | دالة |
| `RL_تيست_ريديس_كلوستير_كلوستير_ينف_فرّغ_اند_ريلود` | `RLTest.redis_cluster.ClusterEnv.dumpAndReload` | دالة |
| `RL_تيست_ريديس_كلوستير_كلوستير_ينف_فلوش` | `RLTest.redis_cluster.ClusterEnv.flush` | دالة |
| `RL_تيست_ريديس_كلوستير_كلوستير_ينف_مفاتيح` | `RLTest.redis_cluster.ClusterEnv.keys` | دالة |
| `RL_تيست_ريديس_كلوستير_كلوستير_ينف_هل_TLS` | `RLTest.redis_cluster.ClusterEnv.isTLS` | دالة |
| `RL_تيست_ريديس_كلوستير_كلوستير_ينف_هل_تكب` | `RLTest.redis_cluster.ClusterEnv.isTcp` | دالة |
| `RL_تيست_ريديس_كلوستير_كلوستير_ينف_هل_هيلثي` | `RLTest.redis_cluster.ClusterEnv.isHealthy` | دالة |
| `RL_تيست_ريديس_كلوستير_كلوستير_ينف_هل_وب` | `RLTest.redis_cluster.ClusterEnv.isUp` | دالة |
| `RL_تيست_ريديس_كلوستير_كلوستير_ينف_هل_ونيكس_سوكيت` | `RLTest.redis_cluster.ClusterEnv.isUnixSocket` | دالة |
| `RL_تيست_ريديس_كلوستير_كلوستير_ينف_همسيت` | `RLTest.redis_cluster.ClusterEnv.hmset` | دالة |
| `RL_تيست_ريديس_كلوستير_كلوستير_ينف_يكسيستس` | `RLTest.redis_cluster.ClusterEnv.exists` | دالة |
| `RL_تيست_ريديس_كلوستير_كلوستير_ينف_يملك_شوتدون_فيلور` | `RLTest.redis_cluster.ClusterEnv.hasShutdownFailure` | دالة |
| `RL_تيست_ريديس_ينتيربريس_كلوستير_DB` | `RLTest.redis_enterprise_cluster.DB` | دالة |
| `RL_تيست_ريديس_ينتيربريس_كلوستير_شارد` | `RLTest.redis_enterprise_cluster.Shard` | دالة |
| `RL_تيست_ريديس_ينتيربريس_كلوستير_شارد_برودكاست` | `RLTest.redis_enterprise_cluster.Shard.broadcast` | دالة |
| `RL_تيست_ريديس_ينتيربريس_كلوستير_شارد_جلب_كونيكتيون` | `RLTest.redis_enterprise_cluster.Shard.getConnection` | دالة |
| `RL_تيست_ريديس_ينتيربريس_كلوستير_شارد_جلب_ماستير_بورت` | `RLTest.redis_enterprise_cluster.Shard.getMasterPort` | دالة |
| `RL_تيست_ريديس_ينتيربريس_كلوستير_شارد_سيند_ريكويست` | `RLTest.redis_enterprise_cluster.Shard.send_request` | دالة |
| `RL_تيست_ريديس_ينتيربريس_كلوستير_شارد_فرّغ_اند_ريلود` | `RLTest.redis_enterprise_cluster.Shard.dumpAndReload` | دالة |
| `RL_تيست_ريديس_ينتيربريس_كلوستير_ينتيربريس_ريديس_كلوستير_ينف` | `RLTest.redis_enterprise_cluster.EnterpriseRedisClusterEnv` | دالة |
| `RL_تيست_ريديس_ينتيربريس_كلوستير_ينتيربريس_ريديس_كلوستير_ينف_انتظار_كلوستير` | `RLTest.redis_enterprise_cluster.EnterpriseRedisClusterEnv.waitCluster` | دالة |
| `RL_تيست_ريديس_ينتيربريس_كلوستير_ينتيربريس_ريديس_كلوستير_ينف_جلب_OSS_ماستير_نوديس_كونيكتيون_قائمة` | `RLTest.redis_enterprise_cluster.EnterpriseRedisClusterEnv.getOSSMasterNodesConnectionList` | دالة |
| `RL_تيست_ريديس_ينتيربريس_كلوستير_ينتيربريس_ريديس_كلوستير_ينف_جلب_كلوستير_كونيكتيون` | `RLTest.redis_enterprise_cluster.EnterpriseRedisClusterEnv.getClusterConnection` | دالة |
| `RL_تيست_ريديس_ينتيربريس_كلوستير_ينتيربريس_ريديس_كلوستير_ينف_جلب_كونيكتيون` | `RLTest.redis_enterprise_cluster.EnterpriseRedisClusterEnv.getConnection` | دالة |
| `RL_تيست_ريديس_ينتيربريس_كلوستير_ينتيربريس_ريديس_كلوستير_ينف_جلب_ماستير_نوديس_قائمة` | `RLTest.redis_enterprise_cluster.EnterpriseRedisClusterEnv.getMasterNodesList` | دالة |
| `RL_تيست_ريديس_ينتيربريس_كلوستير_ينتيربريس_ريديس_كلوستير_ينف_فرّغ_اند_ريلود` | `RLTest.redis_enterprise_cluster.EnterpriseRedisClusterEnv.dumpAndReload` | دالة |
| `RL_تيست_ريديس_ينتيربريس_كلوستير_ينتيربريس_ريديس_كلوستير_ينف_هل_تكب` | `RLTest.redis_enterprise_cluster.EnterpriseRedisClusterEnv.isTcp` | دالة |
| `RL_تيست_ريديس_ينتيربريس_كلوستير_ينتيربريس_ريديس_كلوستير_ينف_هل_وب` | `RLTest.redis_enterprise_cluster.EnterpriseRedisClusterEnv.isUp` | دالة |
| `RL_تيست_ريديس_ينتيربريس_كلوستير_ينتيربريس_ريديس_كلوستير_ينف_هل_ونيكس_سوكيت` | `RLTest.redis_enterprise_cluster.EnterpriseRedisClusterEnv.isUnixSocket` | دالة |
| `RL_تيست_عشوائي_بورت_جلب_عشوائي_بورت` | `RLTest.random_port.get_random_port` | دالة |
| `RL_تيست_عشوائي_بورت_ريجيستير_بورت` | `RLTest.random_port.register_port` | دالة |
| `RL_تيست_لودير_تيست_فونكتيون` | `RLTest.loader.TestFunction` | دالة |
| `RL_تيست_لودير_تيست_فونكتيون_شورتنام` | `RLTest.loader.TestFunction.shortname` | دالة |
| `RL_تيست_لودير_تيست_فونكتيون_ينيتياليز` | `RLTest.loader.TestFunction.initialize` | دالة |
| `RL_تيست_لودير_تيست_كلاس` | `RLTest.loader.TestClass` | دالة |
| `RL_تيست_لودير_تيست_كلاس_إنشاء_ينستانك` | `RLTest.loader.TestClass.create_instance` | دالة |
| `RL_تيست_لودير_تيست_كلاس_جلب_فونكتيونس` | `RLTest.loader.TestClass.get_functions` | دالة |
| `RL_تيست_لودير_تيست_كلاس_ينيتياليز` | `RLTest.loader.TestClass.initialize` | دالة |
| `RL_تيست_لودير_تيست_لودير` | `RLTest.loader.TestLoader` | دالة |
| `RL_تيست_لودير_تيست_لودير_برينت_تيستس` | `RLTest.loader.TestLoader.print_tests` | دالة |
| `RL_تيست_لودير_تيست_لودير_حمّل_سبيك` | `RLTest.loader.TestLoader.load_spec` | دالة |
| `RL_تيست_لودير_تيست_لودير_حمّل_فيليس` | `RLTest.loader.TestLoader.load_files` | دالة |
| `RL_تيست_لودير_تيست_لودير_سكان_دير` | `RLTest.loader.TestLoader.scan_dir` | دالة |
| `RL_تيست_لودير_تيست_لودير_صفّي_مودوليفار` | `RLTest.loader.TestLoader.filter_modulevar` | دالة |
| `RL_تيست_لودير_تيست_لودير_صفّي_ميثود` | `RLTest.loader.TestLoader.filter_method` | دالة |
| `RL_تيست_لودير_تيست_ميثود` | `RLTest.loader.TestMethod` | دالة |
| `RL_تيست_لودير_تيست_ميثود_شورتنام` | `RLTest.loader.TestMethod.shortname` | دالة |
| `RL_تيست_لودير_تيست_ميثود_ينيتياليز` | `RLTest.loader.TestMethod.initialize` | دالة |
| `RL_تيست_وتيلس_اربط_ليستس` | `RLTest.utils.join_lists` | دالة |
| `RL_تيست_وتيلس_ارجس_قائمة_إلى_قاموس` | `RLTest.utils.args_list_to_dict` | دالة |
| `RL_تيست_وتيلس_انتظار_فور_كون` | `RLTest.utils.wait_for_conn` | دالة |
| `RL_تيست_وتيلس_فيكس_مودوليس` | `RLTest.utils.fix_modules` | دالة |
| `RL_تيست_وتيلس_فيكس_مودوليس_ارجس` | `RLTest.utils.fix_modulesArgs` | دالة |
| `RL_تيست_وتيلس_قسّم_حسب_سيميكولون` | `RLTest.utils.split_by_semicolon` | دالة |
| `RL_تيست_وتيلس_كولورس` | `RLTest.utils.Colors` | دالة |
| `RL_تيست_وتيلس_كولورس_بريد` | `RLTest.utils.Colors.Bred` | دالة |
| `RL_تيست_وتيلس_كولورس_بلوي` | `RLTest.utils.Colors.Blue` | دالة |
| `RL_تيست_وتيلس_كولورس_بولد` | `RLTest.utils.Colors.Bold` | دالة |
| `RL_تيست_وتيلس_كولورس_جري` | `RLTest.utils.Colors.Gray` | دالة |
| `RL_تيست_وتيلس_كولورس_جرين` | `RLTest.utils.Colors.Green` | دالة |
| `RL_تيست_وتيلس_كولورس_ريد` | `RLTest.utils.Colors.Red` | دالة |
| `RL_تيست_وتيلس_كولورس_سيان` | `RLTest.utils.Colors.Cyan` | دالة |
| `RL_تيست_وتيلس_كولورس_يلو` | `RLTest.utils.Colors.Yellow` | دالة |
| `RL_تيست_وتيلس_هل_جيثوب_اكتيونس` | `RLTest.utils.is_github_actions` | دالة |
| `RL_تيست_وتيلس_يكسباند_بيناري` | `RLTest.utils.expandBinary` | دالة |
| `RL_تيست_يكسيستس_ريديس_يكسيستس_ريديس_ينف` | `RLTest.exists_redis.ExistsRedisEnv` | دالة |
| `RL_تيست_يكسيستس_ريديس_يكسيستس_ريديس_ينف_إيقاف_ينف` | `RLTest.exists_redis.ExistsRedisEnv.stopEnv` | دالة |
| `RL_تيست_يكسيستس_ريديس_يكسيستس_ريديس_ينف_بدء_ينف` | `RLTest.exists_redis.ExistsRedisEnv.startEnv` | دالة |
| `RL_تيست_يكسيستس_ريديس_يكسيستس_ريديس_ينف_برودكاست` | `RLTest.exists_redis.ExistsRedisEnv.broadcast` | دالة |
| `RL_تيست_يكسيستس_ريديس_يكسيستس_ريديس_ينف_برينت_ينف_بيانات` | `RLTest.exists_redis.ExistsRedisEnv.printEnvData` | دالة |
| `RL_تيست_يكسيستس_ريديس_يكسيستس_ريديس_ينف_تشيك_يكسيت_كود` | `RLTest.exists_redis.ExistsRedisEnv.checkExitCode` | دالة |
| `RL_تيست_يكسيستس_ريديس_يكسيستس_ريديس_ينف_جلب_OSS_ماستير_نوديس_كونيكتيون_قائمة` | `RLTest.exists_redis.ExistsRedisEnv.getOSSMasterNodesConnectionList` | دالة |
| `RL_تيست_يكسيستس_ريديس_يكسيستس_ريديس_ينف_جلب_سلاف_كونيكتيون` | `RLTest.exists_redis.ExistsRedisEnv.getSlaveConnection` | دالة |
| `RL_تيست_يكسيستس_ريديس_يكسيستس_ريديس_ينف_جلب_كونيكتيون` | `RLTest.exists_redis.ExistsRedisEnv.getConnection` | دالة |
| `RL_تيست_يكسيستس_ريديس_يكسيستس_ريديس_ينف_جلب_كونيكتيون_حسب_مفتاح` | `RLTest.exists_redis.ExistsRedisEnv.getConnectionByKey` | دالة |
| `RL_تيست_يكسيستس_ريديس_يكسيستس_ريديس_ينف_جلب_ماستير_نوديس_قائمة` | `RLTest.exists_redis.ExistsRedisEnv.getMasterNodesList` | دالة |
| `RL_تيست_يكسيستس_ريديس_يكسيستس_ريديس_ينف_فرّغ_اند_ريلود` | `RLTest.exists_redis.ExistsRedisEnv.dumpAndReload` | دالة |
| `RL_تيست_يكسيستس_ريديس_يكسيستس_ريديس_ينف_فلوش` | `RLTest.exists_redis.ExistsRedisEnv.flush` | دالة |
| `RL_تيست_يكسيستس_ريديس_يكسيستس_ريديس_ينف_مفاتيح` | `RLTest.exists_redis.ExistsRedisEnv.keys` | دالة |
| `RL_تيست_يكسيستس_ريديس_يكسيستس_ريديس_ينف_هل_TLS` | `RLTest.exists_redis.ExistsRedisEnv.isTLS` | دالة |
| `RL_تيست_يكسيستس_ريديس_يكسيستس_ريديس_ينف_هل_تكب` | `RLTest.exists_redis.ExistsRedisEnv.isTcp` | دالة |
| `RL_تيست_يكسيستس_ريديس_يكسيستس_ريديس_ينف_هل_وب` | `RLTest.exists_redis.ExistsRedisEnv.isUp` | دالة |
| `RL_تيست_يكسيستس_ريديس_يكسيستس_ريديس_ينف_هل_ونيكس_سوكيت` | `RLTest.exists_redis.ExistsRedisEnv.isUnixSocket` | دالة |
| `RL_تيست_يكسيستس_ريديس_يكسيستس_ريديس_ينف_همسيت` | `RLTest.exists_redis.ExistsRedisEnv.hmset` | دالة |
| `RL_تيست_يكسيستس_ريديس_يكسيستس_ريديس_ينف_يكسيستس` | `RLTest.exists_redis.ExistsRedisEnv.exists` | دالة |
| `RL_تيست_ينتيربريس_بيناريريبو_بيناري_ريبوسيتوري` | `RLTest.Enterprise.binaryrepo.BinaryRepository` | دالة |
| `RL_تيست_ينتيربريس_بيناريريبو_بيناري_ريبوسيتوري_دونلود_بيناريس` | `RLTest.Enterprise.binaryrepo.BinaryRepository.download_binaries` | دالة |
| `RL_تيست_ينتيربريس_دمك_دمك` | `RLTest.Enterprise.Dmc.Dmc` | دالة |
| `RL_تيست_ينتيربريس_دمك_دمك_إيقاف` | `RLTest.Enterprise.Dmc.Dmc.Stop` | دالة |
| `RL_تيست_ينتيربريس_دمك_دمك_بدء` | `RLTest.Enterprise.Dmc.Dmc.Start` | دالة |
| `RL_تيست_ينتيربريس_دمك_دمك_برينت_ينف_بيانات` | `RLTest.Enterprise.Dmc.Dmc.PrintEnvData` | دالة |
| `RL_تيست_ينتيربريس_كس_موك_كس_موك` | `RLTest.Enterprise.CcsMock.CcsMock` | دالة |
| `RL_تيست_ينتيربريس_كس_موك_كس_موك_إنشاء_بدب` | `RLTest.Enterprise.CcsMock.CcsMock.create_bdb` | دالة |
| `RL_تيست_ينتيربريس_كس_موك_كس_موك_إيقاف` | `RLTest.Enterprise.CcsMock.CcsMock.Stop` | دالة |
| `RL_تيست_ينتيربريس_كس_موك_كس_موك_بدء` | `RLTest.Enterprise.CcsMock.CcsMock.Start` | دالة |
| `RL_تيست_ينتيربريس_كس_موك_كس_موك_برينت_ينف_بيانات` | `RLTest.Enterprise.CcsMock.CcsMock.PrintEnvData` | دالة |
| `RL_تيست_ينتيربريس_كس_موك_كس_موك_جينيرات_ارجس` | `RLTest.Enterprise.CcsMock.CcsMock.generateArgs` | دالة |
| `RL_تيست_ينتيربريس_كس_موك_كس_موك_حدّث_بدب_ريديس_قائمة` | `RLTest.Enterprise.CcsMock.CcsMock.update_bdb_redis_list` | دالة |
| `RL_تيست_ينتيربريس_كس_موك_كس_موك_سيتوب` | `RLTest.Enterprise.CcsMock.CcsMock.setup` | دالة |
| `RL_تيست_ينتيربريس_كس_موك_كس_موك_ضبط_سيرفير_كس_قيم` | `RLTest.Enterprise.CcsMock.CcsMock.set_server_ccs_values` | دالة |
| `RL_تيست_ينف_تيست_اسيرتيون_فيلور` | `RLTest.env.TestAssertionFailure` | دالة |
| `RL_تيست_ينف_جين_ديبريكاتيد` | `RLTest.env.genDeprecated` | دالة |
| `RL_تيست_ينف_ديفاولتس` | `RLTest.env.Defaults` | دالة |
| `RL_تيست_ينف_ديفاولتس_جلب_كوارجس` | `RLTest.env.Defaults.getKwargs` | دالة |
| `RL_تيست_ينف_ديفاولتس_ينف_فاكتوري` | `RLTest.env.Defaults.env_factory` | دالة |
| `RL_تيست_ينف_كويري` | `RLTest.env.Query` | دالة |
| `RL_تيست_ينف_كويري_ابلي` | `RLTest.env.Query.apply` | دالة |
| `RL_تيست_ينف_كويري_بريتي_برينت` | `RLTest.env.Query.prettyPrint` | دالة |
| `RL_تيست_ينف_كويري_خطأ` | `RLTest.env.Query.error` | دالة |
| `RL_تيست_ينف_كويري_خطأ_2` | `RLTest.env.Query.false` | دالة |
| `RL_تيست_ينف_كويري_ديبوج_برينت` | `RLTest.env.Query.debugPrint` | دالة |
| `RL_تيست_ينف_كويري_ريس_خطأ` | `RLTest.env.Query.raiseError` | دالة |
| `RL_تيست_ينف_كويري_صحيح` | `RLTest.env.Query.true` | دالة |
| `RL_تيست_ينف_كويري_طبّق` | `RLTest.env.Query.map` | دالة |
| `RL_تيست_ينف_كويري_نو_خطأ` | `RLTest.env.Query.noError` | دالة |
| `RL_تيست_ينف_كويري_نو_يكوال` | `RLTest.env.Query.noEqual` | دالة |
| `RL_تيست_ينف_كويري_نوت_ريس_خطأ` | `RLTest.env.Query.notRaiseError` | دالة |
| `RL_تيست_ينف_كويري_نوت_يحتوي` | `RLTest.env.Query.notContains` | دالة |
| `RL_تيست_ينف_كويري_وك` | `RLTest.env.Query.ok` | دالة |
| `RL_تيست_ينف_كويري_يحتوي` | `RLTest.env.Query.contains` | دالة |
| `RL_تيست_ينف_كويري_يكوال` | `RLTest.env.Query.equal` | دالة |
| `RL_تيست_ينف_ينف` | `RLTest.env.Env` | دالة |
| `RL_تيست_ينف_ينف_أضف_شارد_إلى_كلوستير_يف_يكسيستس` | `RLTest.env.Env.addShardToClusterIfExists` | دالة |
| `RL_تيست_ينف_ينف_إعادة_محاولة_ويث_ردب_ريلود` | `RLTest.env.Env.retry_with_rdb_reload` | دالة |
| `RL_تيست_ينف_ينف_إعادة_محاولة_ويث_ريلود` | `RLTest.env.Env.retry_with_reload` | دالة |
| `RL_تيست_ينف_ينف_إيقاف` | `RLTest.env.Env.stop` | دالة |
| `RL_تيست_ينف_ينف_إيقاف_ينف_ويث_سيج_فاولت` | `RLTest.env.Env.stopEnvWithSegFault` | دالة |
| `RL_تيست_ينف_ينف_اسيرت_الموست_يكوال` | `RLTest.env.Env.assertAlmostEqual` | دالة |
| `RL_تيست_ينف_ينف_اسيرت_جريتير` | `RLTest.env.Env.assertGreater` | دالة |
| `RL_تيست_ينف_ينف_اسيرت_جريتير_يكوال` | `RLTest.env.Env.assertGreaterEqual` | دالة |
| `RL_تيست_ينف_ينف_اسيرت_خطأ` | `RLTest.env.Env.assertFalse` | دالة |
| `RL_تيست_ينف_ينف_اسيرت_ريسبونس_خطأ` | `RLTest.env.Env.assertResponseError` | دالة |
| `RL_تيست_ينف_ينف_اسيرت_ريسيس` | `RLTest.env.Env.assertRaises` | دالة |
| `RL_تيست_ينف_ينف_اسيرت_صحيح` | `RLTest.env.Env.assertTrue` | دالة |
| `RL_تيست_ينف_ينف_اسيرت_قائمة_يكوال` | `RLTest.env.Env.assertListEqual` | دالة |
| `RL_تيست_ينف_ينف_اسيرت_كمد_وك` | `RLTest.env.Env.assertCmdOk` | دالة |
| `RL_تيست_ينف_ينف_اسيرت_ليس` | `RLTest.env.Env.assertLess` | دالة |
| `RL_تيست_ينف_ينف_اسيرت_ليس_يكوال` | `RLTest.env.Env.assertLessEqual` | دالة |
| `RL_تيست_ينف_ينف_اسيرت_نوت_يحتوي` | `RLTest.env.Env.assertNotContains` | دالة |
| `RL_تيست_ينف_ينف_اسيرت_نوت_يكوال` | `RLTest.env.Env.assertNotEqual` | دالة |
| `RL_تيست_ينف_ينف_اسيرت_نوت_ين` | `RLTest.env.Env.assertNotIn` | دالة |
| `RL_تيست_ينف_ينف_اسيرت_هل_لاشيء` | `RLTest.env.Env.assertIsNone` | دالة |
| `RL_تيست_ينف_ينف_اسيرت_هل_نوت_لاشيء` | `RLTest.env.Env.assertIsNotNone` | دالة |
| `RL_تيست_ينف_ينف_اسيرت_هل_ينستانك` | `RLTest.env.Env.assertIsInstance` | دالة |
| `RL_تيست_ينف_ينف_اسيرت_وك` | `RLTest.env.Env.assertOk` | دالة |
| `RL_تيست_ينف_ينف_اسيرت_يحتوي` | `RLTest.env.Env.assertContains` | دالة |
| `RL_تيست_ينف_ينف_اسيرت_يكسيستس` | `RLTest.env.Env.assertExists` | دالة |
| `RL_تيست_ينف_ينف_اسيرت_يكوال` | `RLTest.env.Env.assertEqual` | دالة |
| `RL_تيست_ينف_ينف_اسيرت_يكوالس` | `RLTest.env.Env.assertEquals` | دالة |
| `RL_تيست_ينف_ينف_اسيرت_ين` | `RLTest.env.Env.assertIn` | دالة |
| `RL_تيست_ينف_ينف_انتظار_كلوستير` | `RLTest.env.Env.waitCluster` | دالة |
| `RL_تيست_ينف_ينف_بدء` | `RLTest.env.Env.start` | دالة |
| `RL_تيست_ينف_ينف_برودكاست` | `RLTest.env.Env.broadcast` | دالة |
| `RL_تيست_ينف_ينف_تشيك_يكسيت_كود` | `RLTest.env.Env.checkExitCode` | دالة |
| `RL_تيست_ينف_ينف_جلب_OSS_ماستير_نوديس_كونيكتيون_قائمة` | `RLTest.env.Env.getOSSMasterNodesConnectionList` | دالة |
| `RL_تيست_ينف_ينف_جلب_رقم_من_فيليد_اسيرتيون` | `RLTest.env.Env.getNumberOfFailedAssertion` | دالة |
| `RL_تيست_ينف_ينف_جلب_سلاف_كونيكتيون` | `RLTest.env.Env.getSlaveConnection` | دالة |
| `RL_تيست_ينف_ينف_جلب_سينجل_ارجس` | `RLTest.env.Env.getSingleArgs` | دالة |
| `RL_تيست_ينف_ينف_جلب_كلوستير_كونيكتيون_يف_نيديد` | `RLTest.env.Env.getClusterConnectionIfNeeded` | دالة |
| `RL_تيست_ينف_ينف_جلب_كونيكتيون` | `RLTest.env.Env.getConnection` | دالة |
| `RL_تيست_ينف_ينف_جلب_كونيكتيون_حسب_مفتاح` | `RLTest.env.Env.getConnectionByKey` | دالة |
| `RL_تيست_ينف_ينف_جلب_ماستير_نوديس_قائمة` | `RLTest.env.Env.getMasterNodesList` | دالة |
| `RL_تيست_ينف_ينف_جلب_ينف_حسب_اسم` | `RLTest.env.Env.getEnvByName` | دالة |
| `RL_تيست_ينف_ينف_جلب_ينف_كوارجس` | `RLTest.env.Env.getEnvKwargs` | دالة |
| `RL_تيست_ينف_ينف_جلب_ينف_نص` | `RLTest.env.Env.getEnvStr` | دالة |
| `RL_تيست_ينف_ينف_جلب_ينفورماتيون_بعد_ديسبوس` | `RLTest.env.Env.getInformationAfterDispose` | دالة |
| `RL_تيست_ينف_ينف_جلب_ينفورماتيون_قبل_ديسبوس` | `RLTest.env.Env.getInformationBeforeDispose` | دالة |
| `RL_تيست_ينف_ينف_ديبوج_برينت` | `RLTest.env.Env.debugPrint` | دالة |
| `RL_تيست_ينف_ينف_ريستارت_اند_ريلود` | `RLTest.env.Env.restartAndReload` | دالة |
| `RL_تيست_ينف_ينف_ريستارت_اند_ريلود_2` | `RLTest.env.Env.restart_and_reload` | دالة |
| `RL_تيست_ينف_ينف_ريلودينج_مكرر` | `RLTest.env.Env.reloadingIterator` | دالة |
| `RL_تيست_ينف_ينف_ريلودينج_مكرر_2` | `RLTest.env.Env.reloading_iterator` | دالة |
| `RL_تيست_ينف_ينف_سكيب` | `RLTest.env.Env.skip` | دالة |
| `RL_تيست_ينف_ينف_سكيب_عند_AOF` | `RLTest.env.Env.skipOnAOF` | دالة |
| `RL_تيست_ينف_ينف_سكيب_عند_تكب` | `RLTest.env.Env.skipOnTcp` | دالة |
| `RL_تيست_ينف_ينف_سكيب_عند_ديبوجير` | `RLTest.env.Env.skipOnDebugger` | دالة |
| `RL_تيست_ينف_ينف_سكيب_عند_سلاف` | `RLTest.env.Env.skipOnSlave` | دالة |
| `RL_تيست_ينف_ينف_سكيب_عند_فيرسيون_سمالير` | `RLTest.env.Env.skipOnVersionSmaller` | دالة |
| `RL_تيست_ينف_ينف_سكيب_عند_كلوستير` | `RLTest.env.Env.skipOnCluster` | دالة |
| `RL_تيست_ينف_ينف_سكيب_عند_ونيكس_سوكيت` | `RLTest.env.Env.skipOnUnixSocket` | دالة |
| `RL_تيست_ينف_ينف_سكيب_عند_ينتيربريس_كلوستير` | `RLTest.env.Env.skipOnEnterpriseCluster` | دالة |
| `RL_تيست_ينف_ينف_ف` | `RLTest.env.Env.v` | دالة |
| `RL_تيست_ينف_ينف_فرّغ_اند_ريلود` | `RLTest.env.Env.dumpAndReload` | دالة |
| `RL_تيست_ينف_ينف_فرّغ_اند_ريلود_2` | `RLTest.env.Env.dump_and_reload` | دالة |
| `RL_تيست_ينف_ينف_فلوش` | `RLTest.env.Env.flush` | دالة |
| `RL_تيست_ينف_ينف_كمد` | `RLTest.env.Env.cmd` | دالة |
| `RL_تيست_ينف_ينف_كومبار_ينفس` | `RLTest.env.Env.compareEnvs` | دالة |
| `RL_تيست_ينف_ينف_مفاتيح` | `RLTest.env.Env.keys` | دالة |
| `RL_تيست_ينف_ينف_هل_تكب` | `RLTest.env.Env.isTcp` | دالة |
| `RL_تيست_ينف_ينف_هل_ديبوجير` | `RLTest.env.Env.isDebugger` | دالة |
| `RL_تيست_ينف_ينف_هل_كلوستير` | `RLTest.env.Env.isCluster` | دالة |
| `RL_تيست_ينف_ينف_هل_كلوستير_2` | `RLTest.env.Env.is_cluster` | دالة |
| `RL_تيست_ينف_ينف_هل_هيلثي` | `RLTest.env.Env.isHealthy` | دالة |
| `RL_تيست_ينف_ينف_هل_وب` | `RLTest.env.Env.isUp` | دالة |
| `RL_تيست_ينف_ينف_هل_ونيكس_سوكيت` | `RLTest.env.Env.isUnixSocket` | دالة |
| `RL_تيست_ينف_ينف_هل_ينتيربريس_ريديس_كلوستير_ينف` | `RLTest.env.Env.is_enterprise_redis_clusterEnv` | دالة |
| `RL_تيست_ينف_ينف_هل_ينتيربيس_كلوستير` | `RLTest.env.Env.isEnterpiseCluster` | دالة |
| `RL_تيست_ينف_ينف_همسيت` | `RLTest.env.Env.hmset` | دالة |
| `RL_تيست_ينف_ينف_يكسبيكت` | `RLTest.env.Env.expect` | دالة |
| `RL_تيست_ينف_ينف_يكسيستس` | `RLTest.env.Env.exists` | دالة |
| `RL_تيست_ينف_ينف_يكسيكوت_كوماند` | `RLTest.env.Env.executeCommand` | دالة |
| `RL_تيست_ينف_ينف_يكسيكوت_كوماند_2` | `RLTest.env.Env.execute_command` | دالة |
| `RL_تيست_ينف_ينف_يملك_شوتدون_فيلور` | `RLTest.env.Env.hasShutdownFailure` | دالة |
| `RL_تيست_ريديس_ستد_SLAVE` | `RLTest.redis_std.SLAVE` | ثابت |
| `RL_تيست_ريديس_ستد_ماستير` | `RLTest.redis_std.MASTER` | ثابت |
| `RL_تيست_ريديس_كلوستير_كلوستير_ستاتوس_ينتيرفال_SEC` | `RLTest.redis_cluster.CLUSTER_STATUS_INTERVAL_SEC` | ثابت |
| `RL_تيست_يكسيستس_ريديس_SLAVE` | `RLTest.exists_redis.SLAVE` | ثابت |
| `RL_تيست_يكسيستس_ريديس_ماستير` | `RLTest.exists_redis.MASTER` | ثابت |
| `RL_تيست_ينتيربريس_بيناريريبو_OS_NAME` | `RLTest.Enterprise.binaryrepo.OS_NAME` | ثابت |
| `RL_تيست_ينتيربريس_بيناريريبو_REPO_ROOT` | `RLTest.Enterprise.binaryrepo.REPO_ROOT` | ثابت |
| `RL_تيست_ينتيربريس_بيناريريبو_ديبيان_PKG_NAME` | `RLTest.Enterprise.binaryrepo.DEBIAN_PKG_NAME` | ثابت |
| `RL_تيست_ينتيربريس_بيناريريبو_ينتيربريس_SUB_فيرسيون` | `RLTest.Enterprise.binaryrepo.ENTERPRISE_SUB_VERSION` | ثابت |
| `RL_تيست_ينتيربريس_بيناريريبو_ينتيربريس_TAR_FILE_NAME` | `RLTest.Enterprise.binaryrepo.ENTERPRISE_TAR_FILE_NAME` | ثابت |
| `RL_تيست_ينتيربريس_بيناريريبو_ينتيربريس_URL` | `RLTest.Enterprise.binaryrepo.ENTERPRISE_URL` | ثابت |
| `RL_تيست_ينتيربريس_بيناريريبو_ينتيربريس_فيرسيون` | `RLTest.Enterprise.binaryrepo.ENTERPRISE_VERSION` | ثابت |
| `RL_تيست_ينتيربريس_دمك_دمك_DMC_LOG_FILE_NAME` | `RLTest.Enterprise.Dmc.Dmc.DMC_LOG_FILE_NAME` | ثابت |
| `RL_تيست_ينتيربريس_كس_موك_كس_موك_CCS_DB_RDB_FILE_NAME` | `RLTest.Enterprise.CcsMock.CcsMock.CCS_DB_RDB_FILE_NAME` | ثابت |
| `RL_تيست_ينتيربريس_كس_موك_كس_موك_CCS_LOG_FILE_NAME` | `RLTest.Enterprise.CcsMock.CcsMock.CCS_LOG_FILE_NAME` | ثابت |
| `RL_تيست_ينتيربريس_كس_موك_كس_موك_CCS_UNIX_سوكيت_افتراضي_PATH` | `RLTest.Enterprise.CcsMock.CcsMock.CCS_UNIX_SOCKET_DEFAULT_PATH` | ثابت |
