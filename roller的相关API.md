ROLLER_TEST/*手机中很常见的一个东西*/

/*part  :   main    selector*/

/*创建一个滚轮*/
````
lv_obj_t *roller1 = lv_roller_create(lv_scr_act());
````

/*设置滚轮的大小*/
````
lv_obj_set_size(roller1,200,100);
//lv_obj_set_size(roller1,200,200);//设置的这个大小，不会改变文字的大小
lv_obj_set_style_text_line_space(roller1,30,LV_STATE_DEFAULT|LV_PART_MAIN);//这个是改变“选中”的大小，也不是改变字体的大小.
````

/*设置选项*/

//normal    infinite
````
//lv_roller_set_options(roller1,"First\nSecond\nThird",LV_ROLLER_MODE_NORMAL);
lv_roller_set_options(roller1,"First\nSecond\nThird",LV_ROLLER_MODE_INFINITE);//最后一次不要加"\n"，不然会有一个空白行
````

/*手动的去选择一个选择，显示默认*/
````
lv_roller_set_selected(roller1,2,LV_ANIM_OFF);//传递index,index默认从0开始
lv_roller_set_visible_row_count(roller1,4);//默认显示几行
````

/*设置样式*/
````
lv_obj_set_style_bg_color(roller1,lv_color_hex(0xEEF034),LV_STATE_DEFAULT|LV_PART_MAIN);
lv_obj_set_style_bg_color(roller1,lv_color_hex(0x5EF0A8),LV_STATE_PRESSED|LV_PART_SELECTED);
lv_obj_set_style_border_color(roller1,lv_color_hex(0xEB15AF),LV_STATE_DEFAULT|LV_PART_SELECTED);
lv_obj_set_style_border_width(roller1,2,LV_STATE_DEFAULT|LV_PART_SELECTED);
lv_obj_set_style_border_color(roller1,lv_color_hex(0xEB15AF),LV_STATE_DEFAULT|LV_PART_MAIN);
lv_obj_set_style_border_width(roller1,2,LV_STATE_DEFAULT|LV_PART_MAIN);
/*设置字体样式*/
lv_obj_set_style_text_color(roller1,lv_color_hex(0x455E59),LV_STATE_DEFAULT|LV_PART_SELECTED);
lv_obj_set_style_text_font(roller1,&lv_font_montserrat_32,LV_STATE_DEFAULT|LV_PART_SELECTED);
````

/*获取选中的选项*/
/*调用回调函数*/
````
lv_obj_add_event_cb(roller1,roller_cb,LV_EVENT_VALUE_CHANGED,NULL);
````



/*配置滚轮的回调函数*/
````
static void roller_cb(lv_event_t *e){
    lv_event_code_t code = lv_event_get_code(e);
    lv_obj_t *target = lv_event_get_target(e);
    if(target == NULL)
        return;
    /*获取选中的选项*/
    /*获取选中的文本*/
    char text[128];
    lv_roller_get_selected_str(target,text,sizeof(text));
    printf("index : %d  str : %s\n",lv_roller_get_selected(target),text);//index默认从0开始
}
````