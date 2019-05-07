Welcome to the diary wiki!
今日重新学习
一；面向切片AOP编程。函数式编程的体现； 传入一个 函数 返回一个函数；
      应用场景， 日志 打印   登陆拦截  高阶组件
二； es5 混合继承 例子 
    function Parent(name) {
         this.name = name

    }
     Parent.prototype.age = '18';
function Child() {
   Parent.call('child');
}
Child.prototype = Object.create(Parent.prototype);
å¯çç»åå¼ç»§æ¿ååé¾ç¤ºæå¾

解释； 1；子类里面调用父类的构造函数能将父类的 实例的属性 继承过来到子类上面；并且 子类的 实例 各自 互不影响，
           2； Object.create  这个函数 是 以 一个对象为 原型 创建一个 新的对象； 新的 对象的constructor 自身有就用自身的 没有 就用 原型的；相当于 改变 啦 这个 新对象的 __proto__ ;  新对象的__proto__ 等于 旧对象;增加啦 新对象的原型链 长度;
           3; 继承的本意 就是  父类 实例 本身上面的 属性 和方法 都继承 到子类 实例本身上面    父类原型上面的方法  继承 到 子类的 原型上面；  可以 直接蒋 父类 原型 先 合并到  子类的原型，也可以 蒋 子类的 原型 继承  自 父类 的原型； 




三  es6 的混合继承
class Parent { }
class Child extends Parent { }
console.log(Child.__proto__ === Parent); // true
console.log(Child.prototype.__proto__ === Parent.prototype); // true
ES6 class ååé¾ç¤ºæå¾
解释：
    es6  estends 关键子 有两条原型链。如 上所示；
  1； ES6 的 class  的 exxtends继承 对比es5 混合继承 多了一个 Object.setPrototypeOf(Child, Parent) 的步骤。

特殊点 
class A extends null { }
console.log(A.__proto__ === Function.prototype); // true
console.log(A.prototype.__proto__ === undefined); // true
用es5 来实现
  'use strict';

function _possibleConstructorReturn(self, call) {
if (!self) {
throw new ReferenceError("this hasn't been initialised - super() hasn't been called");
}
return call && (typeof call === "object" || typeof call === "function") ? call : self;
}

function _inherits(subClass, superClass) {
if (typeof superClass !== "function" && superClass !== null) {
throw new TypeError("Super expression must either be null or a function, not " + typeof superClass);
}
subClass.prototype = Object.create(superClass && superClass.prototype, { constructor: { value: subClass, enumerable: false, writable: true, configurable: true } });
if (superClass) Object.setPrototypeOf ? Object.setPrototypeOf(subClass, superClass) : subClass.__proto__ = superClass;
}

function _classCallCheck(instance, Constructor) {
if (!(instance instanceof Constructor)) {
throw new TypeError("Cannot call a class as a function");
}
}

var Parent = function Parent(name) {
_classCallCheck(this, Parent);

this.name = name;
};

var Child = function(_Parent) {
_inherits(Child, _Parent);

function Child(name, age) {
_classCallCheck(this, Child);

// 调用父类的 constructor(name)
var _this = _possibleConstructorReturn(this, (Child.__proto__ || Object.getPrototypeOf(Child)).call(this, name));

_this.age = age;
return _this;
}

return Child;
}(Parent);

var child1 = new Child('kevin', '18');

console.log(child1);
