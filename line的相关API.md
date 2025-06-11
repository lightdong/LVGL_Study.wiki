/*对一组坐标，依次连接，绘制线段*/
/*part : mian（只有一个主体）*/
/*lv_point_t 是一个结构体数组*/
````
//static lv_point_t my_line[] = {{60,60},{120,120}};
/*如果是想绘制一个三角形，那么要传递四个点，因为是把坐标依次连接*/
static lv_point_t my_line[] = {{60,60},{90,120},{30,120},{60,60}};
lv_line_set_points(line1,my_line,4);
````

/*设置线条的样式*/
````
lv_obj_set_style_line_width(line1,5,LV_STATE_DEFAULT|LV_PART_MAIN);
lv_obj_set_style_line_rounded(line1,true,LV_STATE_DEFAULT|LV_PART_MAIN);//两个不再是一个直角的矩形，而是一个圆点
lv_obj_set_style_line_color(line1,lv_color_hex(0x0000ff),LV_STATE_DEFAULT|LV_PART_MAIN);
lv_obj_set_style_line_opa(line1,LV_OPA_50,LV_STATE_DEFAULT|LV_PART_MAIN);
````

/*翻转坐标（镜像）*/
````
lv_line_set_y_invert(line1,false);
````

/*设置虚线（好像只能是水平线或垂直线）*/
````
lv_obj_set_style_line_dash_width(line1,4,LV_STATE_DEFAULT|LV_PART_MAIN);
lv_obj_set_style_line_dash_gap(line1,15,LV_STATE_DEFAULT|LV_PART_MAIN);
````
