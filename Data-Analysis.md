<div dir="rtl"> عملية تحليل البيانات تختلف باختلاف طبيعه البحث. ماسنذكره هنا هو باستخدام علم تعلم الآلة "Machine Learning" و التحليل بالاعتماد على القاموس "Lexicon Based Approach" و نظام الهجين "Hybrid Approach"</div> 

# <div dir="rtl"> Machine Learning </div> 

# [Weka](https://www.cs.waikato.ac.nz/ml/weka/)
<div dir="rtl"> "عبارة عن حزمة برمجية مفتوحة المصدر تحتوي على مجموعة من الخوارزميات التي تساعد على تحليل واستخراج البيانات (Data mining) [1]" .</div> 
<br>

![](https://i.imgur.com/J1w2DAP.png)

# <div dir="rtl"> ادخال الملف للبرنامج </div> 
## <div dir="rtl"> Arff </div> 
<div dir="rtl">
برنامج ويكا يتطلب ان تكون الملفا بصيغا محدده ليتمكن من فهمها واحدها هي صيغه arff. المقاله الموجوده في [1] تشرح بالتفصيل كيفيه بناء ملف Arff </div> 
<br>

![](https://experienceweka.files.wordpress.com/2016/05/arff-generic.png?w=700)

## <div dir="rtl"> CSV </div> 
<div dir="rtl"> ان كان لديك ملف بصيغه CSV فانه بامكانك تحويله الى صيغه Arff. الموقع التالي يوفر خدمه التحويل </div> 

[CSV2ARFF](http://ikuz.eu/csv2arff/)

![](https://i.imgur.com/eld3JPQ.png)

<div dir="rtl"> 
بعد تجهيز الملف، قم بتشغيل ويكا والضغط على Preprocess -> Open file </div> 
<br>

![](https://i.imgur.com/I3afXaJ.png)

# <div dir="rtl"> التعرف على البرنامج </div> 
<br>
<div dir="rtl"> في هذا القسم سنتعرف على بعض اجزاء البرنامج المهمه مثل Filter / Classification </div> 
<br>

# <div dir="rtl"> Filter </div> 
<div dir="rtl"> المقاله الموجوده في [2] تشرح وتوضح ماهي فائده الفلاتر </div> 
<br> 

![](https://i.imgur.com/YTUc7ZX.png)

# <div dir="rtl">  Classification </div> 
<br>

![](https://i.imgur.com/wF6Zwwj.png)

<div dir="rtl"> 1. يوفر ويكا العديد من الخوارزميات، من هنا يتم اختيار المصنف المناسب  </div> 
<br>
<div dir="rtl"> 2. يوجد 4 اختيارات مختلفه بالنسبه ل Test Option للتعرف على جميعها اتجه الى المقالة [3]   </div> 
<br>
<div dir="rtl"> 3. لبدء عمليه التحليل   </div> 
<br>
<div dir="rtl"> 4. هنا سيتم عرض نتائج المصنف، يوجد العديد من المصطلحات والاختصارات لفهمها اتجه الى المقاله [4]    </div> 
<br>
<div dir="rtl"> 3. لبدء عمليه التحليل   </div> 
<br>

# <div dir="rtl">  Predictions </div> 
<br>

<div dir="rtl"> يمكن القيام بعمليه التنبؤ عندما يكون لديك بيانات لا تعلم ماهي نتيجتها وتود من الاله اكتشافها. على سبيل المثال ادخال عباره وتود اكتشاف اذا ماهي ايجابيه او سلبيه.   </div> 

<div dir="rtl"> لبناء الموديل والذي سيتم من خلاله عمليه التنبؤ ، اتبع الروابط لتعلم الطريقه [5] [6] </div> 
<br>
<br>

[1] ARFF File Simplified in Arabic​: https://units.imamu.edu.sa/rcentres/en/asa/Pages/arff-file.aspx <br> 
[2] WEKA Filters: https://ethraarab.wordpress.com/2015/05/04/weka-filters/ <br> 
[3] WEKA Test Options: https://ethraarab.wordpress.com/2015/05/06/evaluating/<br> 
[4] WEKA Result: https://ethraarab.wordpress.com/2015/05/06/classifier-accuracy/<br> 
[5] https://www.youtube.com/watch?v=jSZ9jQy1sfE&t=432s <br>
[6] https://www.youtube.com/watch?v=zlVJ2_N_Olo
