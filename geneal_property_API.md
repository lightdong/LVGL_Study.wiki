/*一些常见的API就是下面这些*/

/*设置部件大小*/

lv_obj_set_width(obj0,50);//改变宽度

lv_obj_set_height(obj0,50);//改变高度
    
lv_obj_set_size(obj0,120,120);//改变尺寸,在这个API里面其实是调用的前两个函数



/*设置部件位置*/

lv_obj_set_x(obj1,50);

lv_obj_set_y(obj1,50);

lv_obj_set_pos(btn1,100,100);

/*设置部件对齐（父子类）*/

lv_obj_set_align(obj2,LV_ALIGN_BOTTOM_MID);

lv_obj_set_align(obj3,LV_ALIGN_RIGHT_MID);

lv_obj_set_align(obj4,LV_ALIGN_LEFT_MID);

lv_obj_align(obj4,LV_ALIGN_BOTTOM_MID,40,40);//可以在对齐的基础上进行移动

/*设置部件对齐（兄弟类）*/

/*父子关系的部件对齐的方式有9种，兄弟关系的部件对齐的方式有18种*/

lv_obj_align_to(obj2,obj1,LV_ALIGN_OUT_BOTTOM_RIGHT,0,0);

lv_obj_align_to(obj2,obj1,LV_ALIGN_OUT_RIGHT_MID,0,0);

lv_obj_align_to(obj2,obj1,LV_ALIGN_OUT_RIGHT_MID,40,0);

lv_obj_align_to(obj2,obj1,LV_ALIGN_OUT_LEFT_MID,0,0);

lv_obj_align_to(obj2,obj1,LV_ALIGN_LEFT_MID,0,0);





