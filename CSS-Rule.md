# 目录

- `_common/` 下存放通用的css，包括:   
   - `reset.scss` 浏览器默认样式的重置，主要是边距等。  
   - `layout.scss` 页面structure  
   - `basic.scss` 通用基础样式 包括：字体、链接样式、各种级别标题样式
   - `ui.scss` 独立小组件样式。包括：各种按钮、表单元素等。 


- `_widget/` 下存放页面复杂组件的css。  
   - `_widget/header/header.scss` header组件的css。  
     `项目-组件-`class以此为前缀。比如项目为hanabishi，前缀为 `hb-header-`    

- `products/` 没有下划线的目录为单页面路径 
   - `products/products.scss` products页面的css，只在该页面使用的样式。  
     `项目-页面-`class以此为前缀。比如项目为hanabishi，前缀为 `hb-products-`

# 命名规则

- `ui.scss` → `ui-`
- `_widget/` → `hb-header-`
- `products/` → `hb-products-`


# 文件说明

## layout.scss
```css
#header{}
#footer{}
#aside{}
```

## basic.scss
```scss

/*================================
          single class
================================*/
._tl{text-align: left;}
._tc{text-align: center;}
._tr{text-align: right;}
._f12{font-size: 12px;}
._f14{font-size: 14px;}
._f16{font-size: 16px;}
._fl{float: left;}
._fr{float: right;}

/*================================
          element style
================================*/
a{}
a:hover{}

input[type='text']{}

```

## ui.scss
```scss
/*================================
          ui-button
================================*/
.ui-button{
    /*size*/
    &.-small{}
    &.-middle{}
    &.-big{}
    /*color theme*/
    &.-control{}
    &.-primary{}
}

/*================================
          ui-dialog
================================*/
.ui-dialog{
    .ui-dialog-title{}
    .ui-dialog-body{}
    .ui-dialog-footer{}

    /*color theme*/
    &.-error{}
    &.-remind{}
}

/*================================
          datepicker reset
================================*/
.ui-datepicker{}
```


