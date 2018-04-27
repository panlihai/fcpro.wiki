# step1：继承父类
## 继承ParentListComponent
`import { Component } from '@angular/core';//导入angular组件注解

import { Router, ActivatedRoute } from '@angular/router';//导入路由服务Router；路由活动参数服务ActivatedRoute

import { SysappService } from '../services/sysapp.service';//导入当前主对象服务，请查看服务编码规范[组件服务](../主对象服务编码规范)

import { FCEVENT } from 'fccomponent/fc';//导入组件事件类型

import { ParentlistComponent } from 'fccomponent';//导入列表父类

@Component({//声明组件类

  selector: 'sysapplist',//选择器名称

  template: '

<fc-layoutcol fcSpans="2,9" style="height:100%;" class="layoutcol-full">

    <fc-layoutpanel fccontent1>

      <fc-list fccontent fcAppid="SYSPRODUCT" [fcFieldCode]="'PNAME'" [fcOption]="mainService.listOptions" (fcEvent)="listEvent($event)"></fc-list>

    </fc-layoutpanel>

    <fc-layoutpanel fcFull="true" fccontent2 fcTitle="元数据列表">    

      <fc-tlblist [fcAppid]="appId" (fcEvent)="tlblistEvent($event)" fcheader></fc-tlblist>

      <fc-layoutrow fcSpan="40" style="height:90%;" fccontent>

        <fc-searchlist  [fcAppid]="appId" fccontent1 (fcEvent)="searchlistEvent($event)"></fc-searchlist>

        <fc-listdata  fccontent2 style="height:100%;" [fcAppid]="appId" [fcOption]="mainService.listOptions" (fcEvent)="listdataEvent($event)" [fcCondition]="condition"></fc-listdata>

      </fc-layoutrow>

    </fc-layoutpanel>

  </fc-layoutcol> 

', //组件模板

  styles: ['.']//组件样式 可以指定文件名称，使用方式为styleUrl:['./sysapplist.component.css']

})

export class SysapplistComponent extends ParentlistComponent { 

  constructor(public mainService: SysappService,

    public router: Router,

    public activeRoute: ActivatedRoute, private modal: NzModalService) {

    super(mainService, router, activeRoute);

  }

  init(): void {
     
  }
  getDefaultQuery():any {

    return {};

  }

  /**

   * 

   * @param eventName 事件名称

   * @param context 事件参数

   */

  event(eventName: string, context: any): void {

    switch (eventName) {

      case 'modifyField':

        this.mainService.modifyAppFieldName();

        break;

    }

}`

## 实现constructor构造器方法
constructor(public mainService: 主服务类,
    public router: Router,
    public activeRoute: ActivatedRoute, private modal: NzModalService) {
    super(mainService, router, activeRoute);
  }
# step2
编写
