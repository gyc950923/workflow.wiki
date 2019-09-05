Welcome to the workflow wiki!


流程设计器相关说明











文档管理信息表
主题	工作流流程设计器相关说明
版本	V1.0
内容	
关键字	
参考文档	
创建时间	2016-8-25
创建人	邢振军
最新发布日期	





文档变更纪录
更改人	日期	更改内容
邢振军	2016-8-25	创建文件
吴永达	2017-01-12	重新排版文件内容，并补充新的内容
		
		
		
		
		








文档主要评审意见
评审人员	日期	意见
		
		
		
		
		
		








1概要
由于平台关于流程定义部分想参考Activiti框架自带的流程设计器，所以这段时间对此框架做了些研究，并成功把流程设计器所涉及到的代码提取到了自己创建的demo工程中，以备后续平台参考使用，此文件档主要对当前研究情况做一些总结、说明，以达到后续人员能快速上手的目的。
Activiti框架前台主要采用了Vaadin框架， 后台采用Spring框架,其中流程定义设计器部分前台主要使用的是angularJs框架，具体流程设计部分采用的是oryx编辑器。前后台数据交互主要采用json格式，用Maven管理相关工程。

1.1Oryx编辑器
Activiti内置集成了web编辑器 Oryx。该编辑器是德国波茨坦大学哈索普莱特纳研究院（HPI）毕业生团队创建的。 在Signavio之前，Signavio的这些创始人在HPI从2006年开始开发了世界上第一个用于BPMN的web建模器 Oryx，一个学术性开源项目。Oryx就是Signavio Core Components project开源版和Signavio Process Editor商业版的蓝图。 随着Signavio公司的产生，Oryx项目被废弃了、不再进行维护。
2涉及技术简要介绍
2.1Activiti框架
Activiti5是由Alfresco软件在2010年5月17日发布的业务流程管理（BPM）框架，它是覆盖了业务流程管理、工作流、服务协作等领域的一个开源的、灵活的、易扩展的可执行流程语言框架。Activiti基于Apache许可的开源BPM平台，创始人Tom Baeyens是JBoss jBPM的项目架构师，它特色是提供了eclipse插件，开发人员可以通过插件直接绘画出业务。
2.2AngularJs
AngularJs是一款优秀的前端JS框架，已经被用于Google的多款产品当中。AngularJS有着诸多特性，最为核心的是：MVVM、模块化、自动化双向数据绑定、语义化标签、依赖注入等等。
常用标签属性：
		ng-app：声明作用域
		ng-include:将指定html页面包含进来,类似于jsp中的include
		ng-controller:当前节点对应的控制器，因为此框架是前台MVC框架，所以这里的控制器指的是前台js中的定义，控制器中会定义相应的model
		{{}}:输出对应model中的值
		ng-model：指定当前元素使用的model
		ng-repeat:循环输出当前节点,并依次取值赋给当前节点,类似jsp中的forEach
3功能操作说明
3.1区分servlet与sprigmvc请求
当url请求地址中出现“/wf”时，则该请求会被springmvc拦截器拦截，其余url请求地址则被默认的servlet拦截器拦截。

3.2父子之间得值传递
父窗体通过调用window.open()方法打开子窗体，父窗体向子窗体传递参数时，需要将参数写在url的的参数列表中。子窗体可以通过window.parent或window.opener的方式获得父窗体对象，并操作父窗体中的变量或调用父窗体中的函数。
3.3流程模板相关操作
3.3.1	新建流程模板
在/workflow-design/WebContent/editor-app/configuration/toolbar-default-actions.js文件中的newModel: function (services){}定义了新建模板事件。
重要参数描述：_MODEL_ID为旧模板的主键标识，存储在WebContent/modeler.html文件中；uuid为新建模板的主键标识。
3.3.2保存流程模板
在/workflow-design/WebContent/editor-app/configuration/toolbar-default-actions.js文件中的saveModel: function (services){}定义了模板保存事件，触发该事件会弹出保存模态窗口。
重要参数描述：JSON_MODEL为当前画布中流程图序列化好的存储数据格式，
3.3.3打开已存在流程模板
访问流程设计器modeler.html页面时，在url参数列表中带上需要打开的流程模板主键标识modelId。如下图：

注意：url参数列表中的参数会被modeler.html页面的js加工封装成key-value形式的json对象，对象名为paramJson。取参数值例子：var modelId = paramJson.modelId。
3.4顶部工具栏
3.4.1工具栏按钮定义
在workflow-design/WebContent/editor-app/configuration/toolbar.js文件中，修改json串中items对象，便能够修改流程设计器顶部的工具栏按钮。
{
"type" : "button",//组件类型 button为按钮；separator为分割线
    "title" : "TOOLBAR.ACTION.NEW", //按钮名称，对应国际化文件
workflow-design/WebContent/editor-app/i18n/en.json中的key值
    "cssClass" : "editor-icon icon-add", //按钮的font-awesome字体图标，对应css文件
workflow-design/WebContent/editor-app/fonts/awesome/css/font-awesome.css中的样式。具体的图标样式参考网址http://www.bootcss.com/p/font-awesome/
    "action" : "KISBPM.TOOLBAR.ACTIONS.newModel" //按钮触发事件的定义见3.4.2
}
3.4.2工具栏按钮触发事件
在workflow-design/WebContent/editor-app/configuration/toolbar-default-actions.js文件中，定义了工具栏按钮触发事件，事件名称需与顶部工具栏按钮定义中的“action”值对应对应，且以对象的形式声明，例子如下：
KISBPM.TOOLBAR = {
    ACTIONS: {
    	newModel: function (services) {} //具体方法定义
}
}
3.5左侧菜单修改（不含添加）
在workflow-design/src/main/resources/stencilset_cn.json文件中，修改json串中stencils对象(该json数组中的第一个对象BPMNDiagram不能修改)，便能够修改流程设计器左侧菜单中的名称、图标、颜色等。
{
    "type" : "node", //组件类型 node为流程节点，edge为边界
    "id" : "StartNoneEvent",//对组件类型做进一步的种类划分
    "title" : "事件",//标题
    "description" : "A start event without a specific trigger",//组件描述
    "view" : "<?xml version=\"1.0\" encoding=\"UTF-8\" standalone=\"no\"?>\n<svg\n   xmlns=\"http://www.w3.org/2000/svg\"\n   xmlns:oryx=\"http://www.b3mn.org/oryx\"\n   width=\"40\"\n   height=\"40\"\n   version=\"1.0\">\n  <defs></defs>\n  <oryx:magnets>\n  \t<oryx:magnet oryx:cx=\"16\" oryx:cy=\"16\" oryx:default=\"yes\" />\n  </oryx:magnets>\n  <g pointer-events=\"fill\">\n    <circle id=\"bg_frame\" cx=\"16\" cy=\"16\" r=\"15\" stroke=\"#585858\" fill=\"#ffffff\" stroke-width=\"1\"/>\n\t<text font-size=\"11\" \n\t\tid=\"text_name\" \n\t\tx=\"16\" y=\"33\" \n\t\toryx:align=\"top center\" \n\t\tstroke=\"#373e48\"\n\t></text>\n  <	/g>\n</svg>",
    "icon" : "startevent/none.png",//图标
    "groups" : [ "启动事件" ],//组件所属分组
    "propertyPackages" : [ "overrideidpackage", "namepackage", "documentationpackage", "executionlistenerspackage", "initiatorpackage", "formkeydefinitionpackage", "formpropertiespackage" ],
    "hiddenPropertyPackages" : [ ],
    "roles" : [ "sequence_start", "Startevents_all", "StartEventsMorph", "all" ]
  }
3.6右侧画布canvas中的事件
3.6.1画布鼠标双击事件
在workflow-design/WebContent/editor-app/stencil-controller.js文件中定义了画布Canvas的鼠标双击事件$scope.dbc = function() {}。
重要参数描述：_MODEL_ID为当前模板主键标识，存储在存储在workflow-design/WebContent/modeler.html文件中；
3.6.2画布鼠标单击事件
在workflow-design/WebContent/editor-app/editor/oryx.debug.js文件中定义了画布Canvas的相关事件，包括鼠标单击事件handleMouseDown。
注意：该文件中定义了多个handleMouseDown事件。也就是说，在画布中单机鼠标键，会同时触发多个单击事件，每个单击事件分别实现不同的功能。
3.6.3流程节点事件
在workflow-design/WebContent/editor-app/stencil-controller.js文件中定义了流程节点相关事件，包括：


3.6.3.1初始化事件
流程节点初始化事件分以下两种：
3.6.3.1.1从左侧菜单拖拽节点进入画布：

代码位置：editor-app\stencil-controller.js文件$scope.dropCallback函数第1169行起。command对象中封装了流程节点的初始化命令。其中command.shape为需要初始的流程节点对象；item为该对象的模板，即item.id为流程节点的类型。

1.从快捷菜单中添加节点：
代码位置：editor-app\stencil-controller.js文件$scope.quickAddItem函数第748行起。command对象中封装了流程节点的初始化命令。其中command.shape为需要初始的流程节点对象；command.edge为连接该流程节点的线对象。option.connectedShape对象(等价于command.connectedShape)为发起该次初始化事件的源节点。



3.6.3.2属性编辑事件
代码位置：editor-app\stencil-controller.js文件中的$scope.morphShape 函数
3.6.3.3删除事件
代码位置：editor-app\stencil-controller.js文件中的$scope.deleteShape

重要参数描述：stencilItem为当前获得焦点组件的json对象；stencilItem.id则获得当前流程节点的类型；_MODEL_ID为当前流程模板的主键标识，存储在workflow-design/WebContent/modeler.html文件中，resourceId为当前流程节点的主键标识。
3.6.4线的相关事件
3.6.4.1通过快捷菜单初始化线事件
代码位置：editor-app\stencil-controller.js文件$scope.dropCallback函数第1070行起。command对象中封装了流程节点的初始化命令。其中command.shape为连接线对象；command.connectedShape对象为线的开始节点；command.currentReference对象为线的结束节点。

3.6.4.2修改线的连接对象事件
代码位置：editor-app\editor\oryx.debug.js文件$scope.dropCallback函数第1070行起。command对象中封装了流程节点的修改命令。其中command.shape为连接线对象；command.shape.incoming[0]对象为线的开始节点；command.shape.outgoing[0]对象为线的结束节点。


3.6.4.3隐藏/显示线两端docker
在workflow-design/WebContent/editor-app/editor/oryx.debug.js文件中第14053行、14070行定义了线两端docker的隐藏hide: function() {}/显示show: function() {}事件，通过修改这两个方法，能够控制docker的隐藏/显示状态。
最终控制docker隐藏/显示为this.node.setAttributeNS(null, 'visibility', 'visible')方法，其中参数visible显示/hidden隐藏
3.6.4.4线两端docker的拖拽事件
在workflow-design/WebContent/editor-app/editor/oryx.debug.js文件中第21140行定义了线两端docker的拖拽事件handleMouseDown。通过屏蔽该方法，能够屏蔽线的拖拽功能。
4FAQ
4.1问：第一次获取modelId的入口在哪?
答：初始化页面时，根据modelId检索相应的工作流图，代码在editor-app/app.js文件中。如下图所示：

4.2问：如何添加编辑页面的双击事件?
答：由于流程定义过程中，一般会涉及到全局属性的设置，所以现在已增加在空白处双击弹出全局属性设置页面，具体在html文件editor.html中红框处。

    具体的方法实现在stencil-controller.js中。由于组件的双击也会触发到此双击方法，所以在此方法中做了一定的判断用来区分是组件的双击还是空白处的双击。
4.3问：如何修改编辑组件属性方法？
答：由于之前是组件定义和对应组件的属性都在一个大json中，而且属性弹出界面 都是用angularJs来写的，对后续人员修改、扩展很有难度，所以目前的情况是属性这块由原生js弹出态窗口，窗口中用easyUI来实现界面的展现。
具体html文件为editor.html中的如下代码：
			<div class="Oryx_button" 
            	     id="morph-button"
            	     title="{{'BUTTON.ACTION.MORPH.TOOLTIP' | translate}}"
            	     ng-click="morphShape()"
            	     style="display:none">
            	    <img src="editor-app/images/wrench.png"/>
            	</div>
	其中ng-click="morphShape()"为点击后触发的js方法，具体js文件在stencil-controller.js中   $scope.morphShape = function() {}中为该方法的定义部分，可以根据组件类型不同弹出不同的属性窗口。

4.4问：删除组件时如何将对应组件的属性一并删除？
答：由于是外挂的组件属性，所以删除组件时也需要将外挂的属性一并删除，具体html文件为editor.html中的如下代码：
				<div class="Oryx_button" 
            	     id="delete-button" 
            	     title="{{'BUTTON.ACTION.DELETE.TOOLTIP' | translate}}"
            	     ng-click="deleteShape()"
            	     style="display:none">
            	    <img src="editor-app/images/delete.png"/>
            	</div>
其中ng-click="deleteShape()"为点击后触发的js方法，具体js文件在stencil-controller.js中 $scope.morphShape = function() {}中为该方法的定义部分，
		在此方法中调用的为configuration\toolbar-default-actions.js中的deleteItem方法，附
加的属性都在这里通过异步请求来进行删除
