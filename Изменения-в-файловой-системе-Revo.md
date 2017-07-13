### Доработка превью-картинок в админке:
* backend/templates/default/element/tv/renders/input/image.tpl заменить w=400&h=400&aoe=0&far=0 на w=200&h=100&f=png (в двух местах) - меняем размер превью картинок в админке
* backend/templates/default/css/index.css добавить в правило на строке 4711 background: #ccc; - меняем фон под превью картинок (для более корректного отображения PNG)