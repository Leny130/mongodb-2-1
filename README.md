# mongodb-2-1

Что не получилось: версия mongodb v7.0.16-10 JavaScript engine не включить, пробовал изменить сонфиг, но монга не стартует с echo 'setParameter: javascriptEnabled=true' >> /etc/mongod.conf.

Функции

```
var mapFunction = function() {
    for (var i = 0; i < this.stock.length; i++) {
        var stockItem = this.stock[i];
        emit(stockItem.productId, stockItem.quantity);
    }
};

var reduceFunction = function(key, values) {
    return Array.sum(values);
};

db.warehouses.mapReduce(
    mapFunction,
    reduceFunction,
    {
        out: "product_totals",
        query: {} // можно добавить фильтры при необходимости
    }
);

```
// Просмотр результатов
db.product_totals.find().sort({value: -1});

[
  { _id: 4, value: 225 },
  { _id: 6, value: 125 },
  { _id: 2, value: 58 },
  { _id: 5, value: 55 },
  { _id: 1, value: 45 },
  { _id: 8, value: 37 },
  { _id: 9, value: 28 },
  { _id: 10, value: 25 },
  { _id: 3, value: 13 },
  { _id: 7, value: 6 }
]
```
```

```
db.warehouses.aggregate([
  // Разворачиваем массив stock
  { $unwind: "$stock" },
  
  // Группируем по productId и суммируем количество
  {
    $group: {
      _id: "$stock.productId",
      totalQuantity: { $sum: "$stock.quantity" },
      totalReserved: { $sum: "$stock.reserved" },
      warehouseCount: { $sum: 1 }
    }
  },
  
  // Объединяем с коллекцией products для получения названий
  {
    $lookup: {
      from: "products",
      localField: "_id",
      foreignField: "_id",
      as: "productInfo"
    }
  },
  
  // Преобразуем массив в объект
  { $unwind: "$productInfo" },
  
  // Форматируем вывод
  {
    $project: {
      _id: 0,
      productId: "$_id",
      productName: "$productInfo.name",
      category: "$productInfo.category",
      totalQuantity: 1,
      totalReserved: 1,
      totalAvailable: { $subtract: ["$totalQuantity", "$totalReserved"] },
      warehouseCount: 1
    }
  },
  
  // Сортируем по убыванию общего количества
  { $sort: { totalQuantity: -1 } }
]);
```
```
{ "totalQuantity" : 225, "totalReserved" : 40, "warehouseCount" : 2, "productId" : 4, "productName" : "Футболка хлопковая", "category" : "Одежда", "totalAvailable" : 185 }
{ "totalQuantity" : 125, "totalReserved" : 18, "warehouseCount" : 2, "productId" : 6, "productName" : "Книга 'Искусство программирования'", "category" : "Книги", "totalAvailable" : 107 }
{ "totalQuantity" : 58, "totalReserved" : 18, "warehouseCount" : 2, "productId" : 2, "productName" : "iPhone 15 Pro", "category" : "Электроника", "totalAvailable" : 40 }
{ "totalQuantity" : 55, "totalReserved" : 13, "warehouseCount" : 2, "productId" : 5, "productName" : "Наушники Sony WH-1000XM4", "category" : "Электроника", "totalAvailable" : 42 }
{ "totalQuantity" : 45, "totalReserved" : 10, "warehouseCount" : 3, "productId" : 1, "productName" : "Ноутбук Dell XPS 13", "category" : "Электроника", "totalAvailable" : 35 }
{ "totalQuantity" : 37, "totalReserved" : 11, "warehouseCount" : 2, "productId" : 8, "productName" : "Микрофон Blue Yeti", "category" : "Электроника", "totalAvailable" : 26 }
{ "totalQuantity" : 28, "totalReserved" : 6, "warehouseCount" : 2, "productId" : 9, "productName" : "Офисное кресло", "category" : "Мебель", "totalAvailable" : 22 }
{ "totalQuantity" : 25, "totalReserved" : 5, "warehouseCount" : 2, "productId" : 10, "productName" : "Игровая консоль PlayStation 5", "category" : "Электроника", "totalAvailable" : 20 }
{ "totalQuantity" : 13, "totalReserved" : 3, "warehouseCount" : 2, "productId" : 3, "productName" : "Кофемашина DeLonghi", "category" : "Бытовая техника", "totalAvailable" : 10 }
{ "totalQuantity" : 6, "totalReserved" : 1, "warehouseCount" : 1, "productId" : 7, "productName" : "Беговая дорожка", "category" : "Спорт", "totalAvailable" : 5 }
```
