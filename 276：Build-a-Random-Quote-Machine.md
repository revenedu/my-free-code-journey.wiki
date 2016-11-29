当你看不到右边的视频时，说明你还身处防火墙中，赶紧翻墙去体验自由无阻碍的互联网。

如果你还不明白翻墙对个人成长的重要性，请去看电影《肖申克的救赎》。

目标: 设计一个功能类似于: http://codepen.io/FreeCodeCamp/full/bELoPJ的应用。

规则#1: 代码是开源的，你可以借鉴，但请不要抄袭。

规则#2: 用你喜爱的任何库来定制属于你自己的风格，实现下面的功能。

功能#1: 点击一个按钮就生存一个新的随机引用短语。

功能#1: 点击一个按钮就把这个引用短语发到twitter中。

当你遇到困难的时候，记得查看错误提示、阅读文档、搜索、提问。

当你完成了这个项目，请点击 "我已经完成了这个挑战" 按钮，输入你的项目在CodePen上的链接。

你可以分享这个项目给huluoyang或聊天室来获得反馈。

首先完全无头绪的我参考了标准代码 ，准备先参透几份别人的版本再孕育出自己的版本。
第一份参考代码的js脚本如下：
// 第一段代码的解释来源于http://www.programgo.com/article/78373037120/
在web开发过程中难免要用到iframe，但当连接超时或跳转到公共页面时就会出现超时页面显示在iframe中，这时我们就需要跳出这个iframe到达一个公共页面去。
首先跳转到一个中间页，这个页面用于判断是否在iframe中，在页面加载的过程中调用如下代码：
<script type="text/javascript"> 
function isIFrameSelf(){
try{if(window.top ==window){
return false;
}else{
return true;
}}
catch(e){return true;}}  
function toHome(){ if(!isIFrameSelf()){ window.location.href="http://g21121.iteye.com";}}   
</script>  
//try...catch...具体示例详见https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/try...catch
SyntaxEDIT
try {
   try_statements
}
[catch (exception_var_1 if condition_1) { // non-standard
   catch_statements_1
}]
...
[catch (exception_var_2) {
   catch_statements_2
}]
[finally {
   finally_statements
}]
try_statements
The statements to be executed.
catch_statements_1, catch_statements_2
Statements that are executed if an exception is thrown in the try block.
exception_var_1, exception_var_2
An identifier to hold an exception object for the associated catch clause.
condition_1
A conditional expression.
finally_statements
Statements that are executed after the try statement completes. These statements execute regardless of whether or not an exception was thrown or caught.

< /script>  
var colors = ['#16a085', '#27ae60', '#2c3e50', '#f39c12', '#e74c3c', '#9b59b6', '#FB6964', '#342224', "#472E32", "#BDBB99", "#77B1A9", "#73A857"];
var currentQuote = '',
    currentAuthor = '';
function openURL(url) {//window.open语法：var windowObjectReference = window.open(strUrl, strWindowName, [strWindowFeatures]);
    window.open(url, 'Share', 'width=550, height=400, toolbar=0, scrollbars=1 ,location=0 ,statusbar=0,menubar=0, resizable=0');
}

function getQuote() {
    $.ajax({
        headers: {
            "X-Mashape-Key": "OivH71yd3tmshl9YKzFH7BTzBVRQp1RaKLajsnafgL2aPsfP9V",
            Accept: "application/json",
            "Content-Type": "application/x-www-form-urlencoded"
        },
        url: 'https://andruxnet-random-famous-quotes.p.mashape.com/cat=',
        success: function(response) {
            var r = JSON.parse(response);
            currentQuote = r.quote;
            currentAuthor = r.author;
            if (inIframe()) {
                $('#tweet-quote').attr('href', 'https://twitter.com/intent/tweet?hashtags=quotes&related=freecodecamp&text=' + encodeURIComponent('"' + currentQuote + '" ' + currentAuthor));
                $('#tumblr-quote').attr('href', 'https://www.tumblr.com/widgets/share/tool?posttype=quote&tags=quotes,freecodecamp&caption=' + encodeURIComponent(currentAuthor) + '&content=' + encodeURIComponent(currentQuote));
            }
            $(".quote-text").animate({
                    opacity: 0
                }, 500,
                function() {
                    $(this).animate({
                        opacity: 1
                    }, 500);
                    $('#text').text(r.quote);
                });

            $(".quote-author").animate({
                    opacity: 0
                }, 500,
                function() {
                    $(this).animate({
                        opacity: 1
                    }, 500);
                    $('#author').html(r.author);
                });

            var color = Math.floor(Math.random() * colors.length);
            $("html body").animate({
                backgroundColor: colors[color],
                color: colors[color]
            }, 1000);
            $(".button").animate({
                backgroundColor: colors[color]
            }, 1000);
        }
    });
}
$(document).ready(function() {
    getQuote();
    $('#new-quote').on('click', getQuote);
    $('#tweet-quote').on('click', function() {
        if (!inIframe()) {
            openURL('https://twitter.com/intent/tweet?hashtags=quotes&related=freecodecamp&text=' + encodeURIComponent('"' + currentQuote + '" ' + currentAuthor));
        }
    });
    $('#tumblr-quote').on('click', function() {
        if (!inIframe()) {
            openURL('https://www.tumblr.com/widgets/share/tool?posttype=quote&tags=quotes,freecodecamp&caption=' + encodeURIComponent(currentAuthor) + '&content=' + encodeURIComponent(currentQuote));
        }
    });
});
