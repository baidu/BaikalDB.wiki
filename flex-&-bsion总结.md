

## 类型总结：
YYSTYPE：语法结构转换后的语法内容，就是.y文件的union，也可以自己裸写union，定义宏YYSTYPE_IS_DECLARED

YYLTYPE：词法/语法的位置信息，也可以自定义struct，定义宏：YYLTYPE_IS_DECLARED，定义一个语法多个token的合并规则YYLLOC_DEFAULT

.y文件的$1 $2就是对应语法的YYSTYPE转换信息。$$代表本次语法，相当于返回值

.y文件的@1 @2就是对应语法的YYLTYPE位置信息

yyscan_t：是扫描器，暴露的是void*，内部封装了结构：yyguts_t。暴露一些函数和宏获取内部信息。

token：就是flex读取到的一个词法结构，每次调用lex函数，都会返回一个值（例如：SELECT、STRING_LIT），token也可以跟一个值（YYSTYPE）

type：就是yacc规约出的一个语法内容，需要跟一个值（YYSTYPE）

YY_USER_ACTION：flex中自定义解析每个token后的动作，我们是处理了每个token的位置信息




## yacc处理流程：
SqlParser::parse调用sql_parse

sql_parse反复调用sql_lex获取YYSTYPE和YYLTYPE




## 知识文档，看到好的文档可以加到这里
[https://zhuanlan.zhihu.com/p/143867739](https://zhuanlan.zhihu.com/p/143867739)    基础知识

[https://www.infradead.org/~tgr/libnl/doc/api/structYYLTYPE.html](https://www.infradead.org/~tgr/libnl/doc/api/structYYLTYPE.html)    类型手册




#### [Flex：fast lexical analyzer generator](https://en.wikipedia.org/wiki/Flex_(lexical_analyser_generator))
Flex是一个词法分析工具，主要由一系列带有指令的正则表达式组成，这些指令确定了正则表达式匹配后相应的动作(action)，词法分析可以称为lexical analysis，或称scanning； 词法分析把输入分割成一个个有意义的词块，称为记号（token）；

PART 1
%{
definitions
%}
options 
%%

PART 2 

rules and actions

%%

PART 3 

subroutines


%{
int chars = 0;
int words = 0;
int lines = 0;
%}

%%
[a-zA-Z]+ {words++; chars += strlen(yytext); }
\n        { chars++; lines++; }
.         { chars++; }
%%

int main(int argc, char **argv) {
    yylex();
    printf("%d - %d - %d\n", lines, chars, words);
    return 0;
}

// flex xxx.l
// gcc xxx.l -lfl


flex分三部分，由%%分割

* 第一部分包含声明和选项设置，这部分会被拷贝到生成的C文件开头
* 第二部分是一系列的模式和动作
    * 模式如果加引号则告诉flex使用引号内文本的原义，而不是正则表达式

* 第三部分是会拷贝到生成的词法分析器里的C代码
* 前两部分是必须的，可以为空，第三部分和前面的%%可以省略
* %{和%}必须顶格

flex词法分析器返回一个token时，会返回记号编号(token number)和记号值(token's value)，如果没有对应的模式匹配，flex会继续向前分析。

flex词法分析器的模式使用正则表达式语言：

* .：匹配除换行符(\n)以外的任意单字符；
* []：字符类(character class)，匹配中括号中的任意字符，抑扬符号(^)表示取反，破折号(-)表示字符范围，要匹配-或者]将他们放在[之后；
* [a-z]{-}[jv]：包含的字符是前一个字符类减去后一个字符类的结果；
* ^：在正则表达式开头表示匹配行首，在中括号中表示补集；
* $：在正则表达式的最后表示匹配行尾；
* {}：当花括号中带有一个或两个数字时，表示前一个模式可以匹配的最小和最大次数；
* \：转义符；
* *：匹配零个或多个前面的表达式；
* +：匹配一个或多个前面的表达式；
* ？：匹配零个或一个前面的表达式；
* |：选择(alternative)操作符；
* "..."：引号中的字符为字面值；
* ()：把一系列的正则表达式组成一个新的正则表达式；
* /：尾部上下文(trailing context)，匹配斜线前的正则表达式，但要求其后紧跟着斜线后的表达式。
    * [Matching trailing context in flex](https://stackoverflow.com/questions/15558684/matching-trailing-context-in-flex/15561300#15561300)


#### flex处理二义性模式
大多数flex程序都具有二义性，相同的输入可能匹配多个模式，处理规则：

* 词法分析器匹配输入时匹配尽可能多的字符串
* 如果两个模式都匹配的话，匹配在程序中更早出现的模式

flex lex.l
gcc lex.yy.c -lfl


#### flex输入
* yytext：指向本次匹配的输入文本
* yylex()：读取一部分输入返回匹配的记号流，包括记号编号(token number)和记号值(token's value)，设NUMBSER=258，token number=258，token's value=匹配的具体值
* yyin：默认读取的文件句柄，在调用yylex之前重新设置yyin即可指定输入
* yywrap()：-lfl小型库定义了默认的main例程和默认版本的yywrap，词法分析器到达yyin的结束位置时，将调用yywrap()，在有另一个输入文件时，yywrap可以调整yyin的值并返回0来重新开始词法分析，如果当前就是真正的输入结束位置，它可以返回1来完成分析，新版开头设置%option noyywrap来关闭
* yyrestart(f)：把打开的文件作为词法分析器的输入，如果新文件已经被赋给yyin，YY_NEW_FILE就等同于yyrestart(yyin)
* YY_BUFFER_STATE：定义了一个单一的输入源来处理输入，包含一个字符串缓冲区以及一些变量和标记，通常会有一个指向所读文件的FILE*，可以创建文件无关的YY_BUFFER_STATE来分析内存字符串，yy_create_buffer创建读取yyin的新缓冲区，yy_switch_to_buffer让词法分析器从缓冲区读入，yy_delete_buffer释放缓冲区，yy_flush_buffer放弃缓冲区的内容，YY_CURRENT_BUFFER当前缓冲区
* 其他创建缓冲区的函数：yy_scan_string("string")分析以空字符结尾的字符串，yy_scan_buffer(char *base, size)分析长度确定的数据流，yy_scan_bytes分析字节流
* input()/unput()：input的调用将返回输入流的下一个字符，它可以帮助我们读取一小段输入而不用定义相应的模式；unput(c)的调用把字符c推回到输入流，这样可以向前查看输入但不处理
    * unput(c)可以向输入加入新的character，下面的action为匹配的token加上()


    {
    int i;
    /* Copy yytext because unput() trashes yytext */
    char *yycopy = strdup( yytext );
    unput( ')' );
    for ( i = yyleng - 1; i >= 0; --i )
        unput( yycopy[i] );
    unput( '(' );
    free( yycopy );
    }


* %yylineno：定义一个yylineno整型变量保存当前行号
* %case-insensitive：大小写无关的词法，yytext匹配的字符串不会改变大小写

总结，输入管理的三个层次：

* 设置yyin来读取所需文件
* 创建并使用YY_BUFFER_STATE输入缓冲区
* 重新定义YY_INPUT

##### flex输出
* yyval:存储token的记号值
* flex总会执行一条默认的规则：所有没有被匹配的输入都拷贝到yyout

. ECHO;
#define ECHO fwrite(yytext, yyleng, 1, yyout)


* 设置%option nodefault关闭默认规则
* %option prefix="xxx"指定使用前缀"xxx"而不是"yy"
* %option outfile="foolex.c"指定词法分析器源文件名

##### 起始状态(start state)
* 指定在特定时刻哪些模式可以被用来匹配
* %x NAME：把NAME定义为起始状态，在任何时候，词法分析器都处在一个起始状态中，并且只匹配这个状态所激活的模式，flex本身定义的起始状态为 %x INITIAL，%x标记NAME为独占(exclusive)的起始状态，意味着当NAME被激活时，只有这个状态中的模式才进行匹配，%s可以用来声明包含(inclusive)的起始状态，允许未标记未任何状态的模式也可以进行匹配
* 宏BEGIN用来切换到另一个起始状态
* REJECT: backup to the next-better match,cannot be used with the ‘-Cf’ or ‘-CF’ options

 %%
    a        |
    ab       |
    abc      |
    abcd     ECHO; REJECT;
    .|\n     /* eat up any unmatched character */
    
// 输入abcd 输出abcdabcaba
// abcd REJECT
// abc  REJECT
// ab   REJECT
// a    REJECT


* 特殊模式<>匹配输入文件的结束
* 宏yyterminate()返回YY_NULL(0)，立即从词法分析器返回，yylineno变量记录行号
* 起始状态可以定义任意多个
* 一个模式紧随在尖括号括起的起始状态名字之后，表示这个模式只在该状态中被激活
* yyless(n):退回读取到的记号，n表明需要保留的字符个数， yyless() is a macro and can only be used in the flex input file
* YY_DECL：重新定义函数添加想要的参数
* yymore()：把下一个记号添加到当前记号中,依赖yyleng的值，所以不要修改yyleng

#### [Bison](https://en.wikipedia.org/wiki/GNU_Bison)
Bison是一个语法分析工具，语法分析可以称为syntax analysis，或称[parsing](https://en.wikipedia.org/wiki/Parsing)； 语法分析主要是确定词法分析记号（token）是如何彼此关联的； Bison程序与flex程序结构相同：声明部分、规则部分、C代码部分。

* 声明部分代码会被原样拷贝到目标分析程序的开头
* %token：记号声明，通常用大写，告诉bison在语法分析时记号的名字
* 每个bison规则中的语法符号都有一个语义值，目标符号(冒号左边的语法符号)的值在动作中代码用$$表示，右边语法符号的语义值依次是$1、$2、...
* 词法分析器返回记号时，记号值存在yyval里
* bison一般从258开始为每个记号编号
* enum yytokentype枚举类型用来定义这些记号和编号
* bison支持LALR(1)(自左向右向前查看一个记号)和GLR(通用自左向右)两种词法分析方法
* %union：声明语法分析器中符号的类型，默认情况下所有的符号值都是整数
* %typeToken：声明Token的类型
* 非token的语法符号必须出现在至少一条规则的左边，如果没有，它就像C程序里没有被引用的变量

##### 移进/规约冲突和操作符优先级(precedence)
语法有歧义，bison无法确定应该先移进符号还是先规约一条规则就会报移进/规约冲突，决定操作符优先级的方法：

* 通过使用不同的语法符号，谁规则**先定义谁有更低的优先级和结合性**——隐式定义
* 单独描述优先级——显示定义
* 结合性决定了具有相同优先级的操作符的结合顺序
    * 自左向右结合：a+b+c——>(a+b)+c
    * 自右向左结合：a=b=c——>a=(b=c)
    * 没有结合顺序

* %left op：左结合
* %right op：右结合
* %nonassoc op：无结合顺序,例如<，如果文法中不允许出现形如a<b<c的句子，则<就是不可结合的）
* %prec NAME：指定优先级和NAME一样
* 只在表达式语法或解决if/then/else语言结构的语法中的"dangling else"冲突时使用优先级规则
* %start定义顶层规则
* 当存在移进/规约冲突时，bison会比较可能移进的记号和可能规约的规则的优先级，如果记号的优先级更高，就移进；如果规则的优先级更高，就规约；如果优先级一样，就检查结合性，如果是左结合就规约，如果是有结合就移进；如果没有结合性就报错

