# خطة نظام التقارير الشهرية الجديد

## الخطوات المكتملة (السابقة)
- [x] إصلاح تنزيل Word + باركود

## الخطوات المكتملة
- [x] 1. data.js: إضافة getMonthName(), getMonthNum(), groupAttendanceByMonthAndWeek()
- [x] 2. script.js: تحديث record ليحفظ monthNum/monthName/year, statsByMonthPart()
- [x] 3. index.html: Reports section → month selector (report-month)
- [x] 4. script.js: updateWeekSelect → updateMonthSelect(), showSection call updateMonthSelect
- [x] 5. حفظ البيانات الشهرية في Firebase

## الخطوات المتبقية
- [ ] 7. تحديث getStudentStats للعرض الشهري مع selector شهري
- [ ] 8. إضافة generateMonthlyReport لجميع الطلاب
- [ ] 9. TODO + test + cleanup



**الهدف**: تقارير شهرية مع % لكل جزء/كلي (12 max), Word جدول أسابيع محدد.



