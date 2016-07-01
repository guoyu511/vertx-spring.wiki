vertx-spring-web 的 Router 类实现方式与基于注解的 [Spring-MVC](http://docs.spring.io/spring/docs/current/spring-framework-reference/html/mvc.html) 类似，每一个 Router 类可以实现多个 handler 方法。

```
@VertxRouter
public class MyRouter {
    @RouterHandler(method = HttpMethod.GET, value = "/test")
    public void testGet(RoutingContext context) {
        context.response().end();
    }
}

```

vertx-spring-web 会根据 xml 中配置的 base-package 在代码包中进行扫描，并解析所有包含 @VertxRouter 的类，并将其声明的 RouterHandler 方法注册到 `HttpServer` 的 Router 上。