> ⚠️注意：这个页面仅仅提供问卷系统的说明，未提供答题系统的说明。

# 数据库结构

问卷系统使用Questionnaire数据库，数据库里有一张QuestionnaireInfo表，存储问卷摘要。其余每一张表存储了一张问卷所需要的数据。

## QuestionnaireInfo表

该表各字段说明如下：

<table>
    <tr>
        <td>ID</td>
        <td>存储问卷的编号，由PHP的uniqid()函数生成，是13位字符串</td>
    </tr>
    <tr>
        <td>Title</td>
        <td>问卷的标题。当用户选择问卷时按照标题查找。问卷标题不允许冲突。</td>
    </tr>
    <tr>
        <td>CreateUser</td>
        <td>创建问卷的用户的学号。是10位字符串。</td>
    </tr>
    <tr>
        <td>CreateDate</td>
        <td>用户发布问卷的时间。在发布时由后台自动获得。</td>
    </tr>
    <tr>
        <td>CloseTime</td>
        <td>结束问卷的时间。创建问卷时由用户指定。格式为`yyyy-mm-dd hh:mm:ss`，
其中时间在创建问卷的时候未指定。</td>
    </tr>
    <tr>
        <td>Important</td>
        <td>记录问卷是否重要。重要问卷值为1，应当优先显示。创建问卷时暂时无法更改此值。</td>
    </tr>
    <tr>
        <td>Filled</td>
        <td>填写问卷的人数。每次有人填写问卷则加一。</td>
    </tr>
</table>

## 问卷表

问卷表表名即为QuestionnaireInfo表中的ID字段。问卷表中每一栏是一个问题，其中第一栏是`User_ID`，是
填写问卷的用户的学号，为10位字符串。之后每一栏的栏目标题是问题题干，不长于255个字符。目前有三种问题：

1. 文本。最大长度为255.

1. 单选。栏目类型为`enum`。选项即该栏目的可选值。

1. 多选。栏目类型为`set`。选项即为栏目的可选值。

问卷表在发布问卷时被创建，在填写问卷时被插入数据。一般不删除。

# 网页源码与数据通信结构

## Dashboard

直接从`GetQuestionnaireInfo.php`里请求一个json数据，绘制Dashboard页面。服务器会根据用户类型决定是否给出创建问卷的按钮。

## 获取某个人的问卷填写情况

该文件直接返回一个json，json内容是用户填写过的和未填写的问卷ID和Title。json结构为：`{"filled":[{"ID":"570e5cf67d1cf","Title":"winjian1"}],"unfilled":[{"ID":"570e5cf1ddbda","Title":"winjian2"}]}`。

## 发布问卷

前端网页文件为`CreateQuestionnaire.html`，后端文件为`CreateQuestionnaireHandler.php`。

前段将需要发布的问卷的信息以json发送给后端。json格式为：
`{"questionnaireTitle":"String[255]","closeDate":"yyyy-mm-dd","questions":quessArray,}`，
其jQuery代码为：
```
$.ajax({
            type:'post',
            url:'CreateQuestionnaireHandler.php',
            data:{
                questionnaireTitle:$("#title").val(),
                closeDate:dueDate,
                questions:quess,
            },
            dataType:'json',
            async:false,
            success:function(json,status){
                alert(json+'\n'+status);
            },
            error:function(XMLHttpRequest, status, errorThrown){
                alert('失败，请重试\n'+'状态：'+status);
            },
        });
```

其中quest是一个对象数组，对象包含三个域：`colum``type``set`，其中`set`域根据`type`域决定是否存在。

后端接受这个json后会首先根据session获得用户名，然后填写`QuestionnaireInfo`表，然后创建一张问卷表。