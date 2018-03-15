# 1、注册服务
```js
var myApp = angular.module("myApp", [])
    .factory('httpInterceptor', [ '$q', '$injector',function($q, $injector) {
        var httpInterceptor = {
            'responseError' : function(response) {
                ......
                return $q.reject(response);
            },
            'response' : function(response) {
                ......
                return response;
            },
            'request' : function(config) {
                ......
                return config;
            },
            'requestError' : function(config){
                ......
                return $q.reject(config);
            }
        }
        return httpInterceptor;
    }
```
# 2、在config中加入拦截响应服务
```js
app.config(function ($httpProvider) {
    $httpProvider.interceptors.push('UserInterceptor');
});
```

