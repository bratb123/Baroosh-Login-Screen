# تطبيق بروش للمجوهرات - Baroosh Luxury App 💍

تطبيق Flutter يعرض واجهة دخول فخمة ونظام تنقل متكامل.

## 1. واجهة تسجيل الدخول (Login Screen)
تم استخدام `TextField` و `ElevatedButton` مع تصميم `Custom Theme` باللون الفضي والداكن.

## 2. نظام التنقل (Stack Navigation)
استخدام `Navigator.push` و `Navigator.pop` للتنقل بين الشاشات وتمرير البيانات.

### صور المخرجات (Screenshots):
*(الصور مأخوذة من مسار المشروع)*

| واجهة الدخول | قائمة المنتجات | تفاصيل المنتج | إشعار الشراء |
| :---: | :---: | :---: | :---: |
| ![Login](073433.png.png) | ![Inventory](073458.png.png) | ![Details](073540.png.png) | ![Confirm](073633.png.png) |

## الدوال المستخدمة:
* **Navigator.push**: للانتقال لشاشة المنتجات.
* **ListView.builder**: لعرض قائمة الخواتم.
* **SnackBar**: لإظهار رسالة نجاح الشراء الأخضر.
