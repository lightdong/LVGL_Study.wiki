SWITCH_TEST/*调试一下开关相关的API*/
/*switch有三个part   mian indicator knob*/
````
lv_obj_t *sw1  = lv_switch_create(lv_scr_act());
````

/*设置部件的样式*/
````
lv_obj_set_style_bg_color(sw1,lv_color_hex(0xD7E8A3),LV_STATE_DEFAULT|LV_PART_MAIN);
lv_obj_set_style_bg_color(sw1,lv_color_hex(0xAF1DF7),LV_STATE_CHECKED|LV_PART_INDICATOR);//选中状态时会生效，才可以正常显示颜色,如何是默认的话不会正常显示
lv_obj_set_style_bg_color(sw1,lv_color_hex(0x407887),LV_STATE_CHECKED|LV_PART_KNOB);
lv_obj_set_style_outline_color(sw1,lv_color_hex(0xD649AF),LV_STATE_CHECKED|LV_PART_MAIN);
lv_obj_set_style_outline_pad(sw1,5,LV_STATE_DEFAULT|LV_PART_MAIN);
lv_obj_set_style_outline_width(sw1,2,LV_STATE_DEFAULT|LV_PART_MAIN);
````

/*设置部件的状态与事件*/
````
lv_obj_add_state(sw1,LV_STATE_CHECKED);
lv_obj_add_flag(sw1,LV_OBJ_FLAG_CHECKABLE);//对于switch来说，选中默认是打开的
lv_obj_add_event_cb(sw1,sw_cb,LV_EVENT_VALUE_CHANGED,NULL);//必须开启，flag_checkable才可以触发这一个事件
````

/*也可以把knob设置得大一点*/
````
lv_obj_set_style_pad_all(sw1,10,LV_STATE_CHECKED|LV_PART_KNOB);
````


/*回调函数*/
````
static void sw_cb(lv_event_t *e){
    lv_obj_t *target = lv_event_get_target(e);
    if(target == NULL)
        return;
    lv_event_code_t code = lv_event_get_code(e);
    if(code == LV_EVENT_VALUE_CHANGED){
        if(true == lv_obj_has_state(target,LV_STATE_CHECKED)){
            printf("open\n");
        }else
            printf("close\n");
    }
}
````
