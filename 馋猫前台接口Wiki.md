*请求的格式，不明确标明的，都是Post接口。且都已formdata的形式发送multiple-parts的post数据。*

*返回的格式，不明确标明的，统一为JSON字符串形式。*

* 用户授权
 *  [注册](#注册)
 *  [登陆](#登陆)

* 用户信息
 * [更改密码](#更改密码)
 * [获取用户常用地址](#获取用户常用地址) (implemented)
 * [添加用户地址](#添加用户地址)
 * [更改用户地址](#更改用户地址)
 * [删除用户地址](#删除用户地址)
 * [获取我的特权信息](#获取我的特权信息)
 * [获取我的成就信息](#获取我的成就信息)

* 包裹
 * [获取当日包裹信息](#获取当日包裹信息)
 
* 商品
 * [获取商品详细信息](#获取商品详细信息)
 * [获取商品评论](#获取商品评论)

* 购物车
 * [添加购物车](#添加购物车)
 * [删除购物车](#删除购物车)
 * [获取购物车列表](#获取购物车列表)
 * [获取购物车数量](#获取购物车数量)
 * [获取购物车总价格](#获取购物车总价格)

* 订单
 * [提交订单](#提交订单)
 * [删除订单](#删除订单)
 * [获取订单列表](#获取订单列表)

* 优惠券
 * [查看我的优惠券](#查看我的优惠券)

### 注册

传参：

````
{
    email:%email%, // type:String
    password:%password% // type:String
}
````

返回:

````
{
    status: %status%, // type:String **这里需要定制全局status规范**
    message : %message%, // type:String 返回的信息 
    data : {}
}
````

**注意： 用户注册后需要向用户邮箱发送激活链接**

### 登陆

传参：

````
{
    email:%email%, // type:String
    password:%password%, // type:String
    isRecord:%isRecord% // type:Bool 是否纪录用户登录信息
}
````

返回:

````
{
    status: %status%, // type:String **这里需要定制全局status规范**
    message : %message%, // type:String 返回的信息 
    data : {}
}
````


### 更改密码

传参：

````
{
    oldPassword:%oldPassword% // type:String
    newPassword:%newPassword%
}
````

返回:

````
{
    status: %status%, // type:String 
    message : %message%, // type:String 返回的信息 
    data : {}
}
````


### 获取用户常用地址
**注意：这个接口需要在session中判断用户是否登陆**
**GET**

/getUserAddress

传参

````
null
````

返回

````
{
status : %status%,
message : %message%,
data : [{
         province: 0,
         city: 1,
         address: 'EF, 258,Tongren Road',
         name: 'kares',
         mobile: '13764656860'
         id : %addressID%, //地址ID
         isDefault : %isDefault% //type : bool ,是否是默认地址
    }]
}
````

### 添加用户地址

**POST**

传参

````
{
     name : %name%, //姓名
     phone: %phone%, //手机
     country : %country%, //国家
     province : %province%,? //省份
     city : %city%, //城市
     addr : %addr%, //地址
}
````

返回

````
{
    status : %status%,
    message : %message%,
    addressID : %addressID%, //地址ID
}
````


### 更改用户地址

**POST**

传参

````
{
     addressID : %addressID%, //地址ID
     name : %name%, //姓名
     phone: %phone%, //手机
     country : %country%, //国家
     province : %province%,? //省份
     city : %city%, //城市
     addr : %addr%, //地址
}
````

返回

````
{
    status : %status%,
    message : %message%
}
````

### 删除用户地址

**POST**

传参

````
{
    addressID : %addressID%
}
````

返回

````
{
    status : %status%,
    message : %message%
}
````
