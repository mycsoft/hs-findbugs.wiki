Welcome to the hs-findbugs wiki!

# Error Code

* **HS_SERVICE_SQL**:在非Dao中发现SQL语句.在Action,Form,Service等非Dao代码中,直接调用SQL语句,会引起扩展性问题.
* **HS_SYSTEM_OUT_PRINT**:在代码中使用了System.out.println. 在代码中使用了System.out.println.应当使用日志方式.如log.info("......")
* **HS_EXCEPTION_PRINT**: 在代码中将异常直接输出.代码中将异常直接输出.
如`ex.printStackTrace().`应当使用日志方式.如`log.warning("......",ex)`.

* **HS_PRJACC_UNSUMMED**:使用项目台帐时,未正确触发汇总.
代码中如调用到创建项目台帐的方法.
           应当在其后调用相应的汇总方法.`PrjAccService.sumPrjAcc();`
* **HS_MORE_RETURN**:方法中使用了了过多的return.*一个方法中尽量只使用一个返回语句.*
* ****:
* ****:
* ****:
* ****:
* ****:
* ****: