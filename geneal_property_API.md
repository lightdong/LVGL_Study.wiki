/*一些常见的API就是下面这些*/

/*设置部件大小*/
````
lv_obj_set_width(obj0,50);//改变宽度
lv_obj_set_height(obj0,50);//改变高度   
lv_obj_set_size(obj0,120,120);//改变尺寸,在这个API里面其实是调用的前两个函数.
````



/*设置部件位置*/
````
lv_obj_set_x(obj1,50);
lv_obj_set_y(obj1,50);
lv_obj_set_pos(btn1,100,100);
````

/*设置部件对齐（父子类）*/
````
lv_obj_set_align(obj2,LV_ALIGN_BOTTOM_MID);
lv_obj_set_align(obj3,LV_ALIGN_RIGHT_MID);
lv_obj_set_align(obj4,LV_ALIGN_LEFT_MID);
lv_obj_align(obj4,LV_ALIGN_BOTTOM_MID,40,40);//可以在对齐的基础上进行移动
````

/*设置部件对齐（兄弟类）*/
````
/*父子关系的部件对齐的方式有9种，兄弟关系的部件对齐的方式有18种*/
lv_obj_align_to(obj2,obj1,LV_ALIGN_OUT_BOTTOM_RIGHT,0,0);
lv_obj_align_to(obj2,obj1,LV_ALIGN_OUT_RIGHT_MID,0,0);
lv_obj_align_to(obj2,obj1,LV_ALIGN_OUT_RIGHT_MID,40,0);
lv_obj_align_to(obj2,obj1,LV_ALIGN_OUT_LEFT_MID,0,0);
lv_obj_align_to(obj2,obj1,LV_ALIGN_LEFT_MID,0,0);
````

#if ALIGN_2/*property : alignment (brother)*/

    /*父子关系的部件对齐的方式有9种，兄弟关系的部件对齐的方式有18种*/
    lv_obj_t *obj1 = lv_obj_create(lv_scr_act());
    lv_obj_t *obj2 = lv_obj_create(lv_scr_act());
    lv_obj_center(obj1);//放到中间看得更清楚一点，不然OUT左边的会没有
    lv_obj_set_size(obj2,60,60);
    //lv_obj_align_to(obj2,obj1,LV_ALIGN_OUT_BOTTOM_RIGHT,0,0);
    //lv_obj_align_to(obj2,obj1,LV_ALIGN_OUT_RIGHT_MID,0,0);
    //lv_obj_align_to(obj2,obj1,LV_ALIGN_OUT_RIGHT_MID,40,0);
    //lv_obj_align_to(obj2,obj1,LV_ALIGN_OUT_LEFT_MID,0,0);
    lv_obj_align_to(obj2,obj1,LV_ALIGN_LEFT_MID,0,0);

#endif // ALIGN_2

/*
修改样式方式一：obj_add_style
               方式二：obj_set_style
方式一的优点是全局存在，可以给不同的部件使用
方式二的优点是可以快速复制大量的相同样式的部件,用方式一的话还要再重新定义一个有关样式的静态变量

一般是两者配合使用，比如说可以obj_set_style后再obj_add_style给覆盖一下

*/
#if STYLE_1/*test_obj_add_style*/
    /*先定义一个静态变量（样式的）并初始化，因为静态变量函数周期内都存在*/
    static lv_style_t style1;
    lv_style_init(&style1);

    /*设置自己想要的样式*/
    lv_style_set_bg_color(&style1,lv_color_hex(0x00ff00));//设置背景颜色,lv_color_hex这个API可以选择RGB888中的哪一个颜色
    //lv_style_set_bg_opa(&style1,LV_OPA_30);//设置背景透明度
    lv_style_set_bg_opa(&style1,LV_OPA_30);

    /*将样式赋给部件，可以添加样式什么时候生效，并且应用到部件中的哪一部分,这里选择应用到默认*/
    lv_obj_t *obj1 = lv_obj_create(lv_scr_act());
    //lv_obj_add_style(obj1,&style1,LV_STATE_DEFAULT);//default是默认的意思

    lv_obj_add_style(obj1,&style1,LV_STATE_PRESSED);//选择在按下时会改变颜色

    /*部件的删除，删除一般不常用*/
   // lv_obj_remove_style_all(obj1);//这个把整个部件都删除了
    //lv_obj_remove_style(obj1,&style1,LV_STATE_DEFAULT);
   //lv_obj_remove_style(obj1,&style1,LV_OPA_30);

#endif // STYLE_1

#if STYLE_2/*test_obj_set_style*/
    lv_obj_t *obj1 = lv_obj_create(lv_scr_act());
    lv_obj_t *obj2 = lv_obj_create(lv_scr_act());
    lv_obj_set_size(obj1,60,60);
    lv_obj_set_size(obj2,60,60);
    lv_obj_set_style_bg_color(obj1,lv_color_hex(0x0000ff),LV_STATE_DEFAULT);
    lv_obj_set_style_bg_opa(obj1,LV_OPA_30,LV_STATE_PRESSED);
    lv_obj_set_style_bg_color(obj1,lv_color_hex(0xff00ff),LV_STATE_DEFAULT);

    lv_obj_set_style_bg_opa(obj2,LV_OPA_30,LV_STATE_PRESSED);
    lv_obj_set_style_bg_color(obj2,lv_color_hex(0xff00ff),LV_STATE_DEFAULT);
    lv_obj_set_align(obj2,LV_ALIGN_BOTTOM_MID);


#endif // STYLE_2

#if STYLE_3/*样式的状态之间的关系*/
    lv_obj_t *obj1 = lv_obj_create(lv_scr_act());
    //lv_obj_set_style_bg_color(obj1,lv_color_hex(0x00ffff),LV_STATE_DEFAULT);
    //lv_obj_set_style_bg_color(obj1,lv_color_hex(0x00ffff),LV_STATE_PRESSED);
    lv_obj_set_style_bg_color(obj1,lv_color_hex(0x00ffff),LV_STATE_FOCUSED);//foucsed这种状态，点一下就有，点别出就会没有，可以用鼠标的光标来理解

    /*再添加一个状态有专门的API*/
    lv_obj_add_state(obj1,LV_STATE_PRESSED); //LV_STATE_FOCUSED | LV_STATE_PRESSED

    /*去除一个状态也有专门的API*/
    //另外clean不能取消默认状态因为至少要有一个状态
    lv_obj_clear_state(obj1,LV_STATE_PRESSED);

    /*判断是否有一个状态也有API*/
    //另外API接口非常多可以自己去尝试
    printf("/***STATE***/\n");
    bool ret = lv_obj_has_state(obj1,LV_STATE_FOCUSED);
    if(ret){
        printf("has this state\n");
    }else{
        printf("has not this state\n");
    }
#endif // STYLE_3

#if PART/*部件中的PART*/
    lv_obj_t *slider1 = lv_slider_create(lv_scr_act());
    lv_obj_set_size(slider1,180,20);
    lv_obj_set_align(slider1,LV_ALIGN_CENTER);

   //lv_obj_set_style_bg_color(slider1,lv_color_hex(0x00ffff),LV_STATE_DEFAULT | LV_PART_MAIN);//去单独修改
    //lv_obj_set_style_bg_opa(slider1,LV_OPA_100,LV_STATE_DEFAULT | LV_PART_MAIN);//部件创建时，主体部分有默认的透明 度，可以自己在这里修改

    /*但是下面是没有办法同时修改两个PART的，因为在LVGL中没有使用掩码，0x020000 | 0x030000 = 0x030000所以说只修改了操作句柄的部分*/
   // lv_obj_set_style_bg_color(slider1,lv_color_hex(0x00ffff),LV_STATE_DEFAULT | LV_PART_MAIN|LV_PART_KNOB);//去单独修改
   /*如果想去修改操作句柄，必须再调用一下API*/
   lv_obj_set_style_bg_color(slider1,lv_color_hex(0x00ffff),LV_STATE_DEFAULT | LV_PART_KNOB);
   /*也可以去更改，状态*/
   //lv_obj_set_style_bg_color(slider1,lv_color_hex(0x00ffff),LV_STATE_PRESSED | LV_PART_KNOB);


   /*最后弄一个总的*/
   lv_obj_set_style_bg_color(slider1,lv_color_hex(0xff0000),LV_STATE_DEFAULT | LV_PART_MAIN);
   lv_obj_set_style_bg_opa(slider1,LV_OPA_100,LV_STATE_DEFAULT|LV_PART_MAIN);

   lv_obj_set_style_bg_color(slider1,lv_color_hex(0x00ff00),LV_STATE_DEFAULT | LV_PART_INDICATOR);

   lv_obj_set_style_bg_color(slider1,lv_color_hex(0x0000ff),LV_STATE_DEFAULT | LV_PART_KNOB);

    /*注意或PART的enum时不是掩码v8.3*/
#endif // PART




