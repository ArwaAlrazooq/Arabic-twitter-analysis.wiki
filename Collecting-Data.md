<div dir="rtl"> 
فيه هذا الخطوة يتطلب منك جمع البيانات من المصدر الذي تريده و تذكر أن العبرة ليست بكثرة البيانات انما بجودتها ونقصد بالجودة في بيانات تويتر هي أن تكون بيانات تم التغريد بها من قبل مستخدمين حقيقين. من المهم معرفة أن تويتر يسمح لك بالحصول على التغريدات بشكل مجاني إذا لم يمض على تاريخ التغريد بها أكثر من أسبوع " سبع أيام فقط" لذلك ينبغي عليك السرعة في سحب البيانات قبل أن يتم منع الوصول إليها. لديك خيار آخر وهو الدفع مقابل الحصول على البيانات ولكن قد تكون هذه العملية مكلفة  </div>


# <div dir="rtl">  طرق و اداوت يمكنك من خلالها سحب البيانات من تويتر</div>
## <div dir="rtl">اذا اردت الحصول على بيانات تويتر بشكل ادق ومفصل استخدم هذه الطريقه</div>

<div dir="rtl">اولا قم بكتابة كود برمجي باستخدام احد اللغات مثل :Java ,R ,Python  ليقوم بالتواصل مع Twitter API  لسحب العدد الذي تريد من البيانات. قمنا برفع عده اكواد بلغات مختلفه (R & Python) في هذه الصفحه
 </div> 

![](https://i.imgur.com/tieteXS.jpg)

<div dir="rtl"> ثم قم بانشاء تطبيق لتحصل على مفاتيح API </div> 

## <div dir="rtl"> - انشاء تطبيق داخل تويتر</div>

![](https://i.imgur.com/E5TDH9L.gif)

<div dir="rtl"> 1. ان لم يكن لديك حساب في تويتر، سجل هنا -> https://twitter.com/signup </div>
<br>
<div dir="rtl"> 2. اتجه الى  https://apps.twitter.com -< Twitter Devolopers apps  </div>
<br>
<div dir="rtl"> 3. اضغط على خيار Create New App </div> 
<br>
<div dir="rtl"> 4.  اكمل البيانات المطلوبه, ان لم يكن لديك موقع يمكنك كتابه https://www.domain.com وتغييره لاحقا   </div> 
<br>
<div dir="rtl"> لقد تم ان شاء تطبيقك الخاص! </div> 

## <div dir="rtl"> - الحصول على مفتاح API </div>

![](https://i.imgur.com/G27eU2m.gif)

<div dir="rtl"> الحصول على مفتاح ال API مهم جدا لانشاء الاتصال مع تويتر والحصول على البيانات  </div>

<div dir="rtl"> 1. اضغط على التطبيق الذي قمت بانشاءه مسبقا </div>
<br>
<div dir="rtl"> 2. اتجه الى Key and Access Tokens </div>
<br>
<div dir="rtl"> 3. ستجد المفاتيح تحت Application Settings </div> 
<br>
<div dir="rtl"> 4.  ستحتاج ايضا  Access Token فلذلك اضغط على Create my access token </div> 
<br>
<div dir="rtl"> 5.  هذه المفاتيح هي التي ستقوم باستخدماها عند طلب البيانات من تويتر </div> 
<br>



## <div dir="rtl"> اذا اردت الحصول على بيانات التغريدات </div>
## <div dir="rtl"> باستخدام اداة Netlytic </div>[Netlytic](https://netlytic.org/)
![](https://i.imgur.com/mvXkkg9.gif)
<div dir="rtl">
في هذا الموقع تحتاج أن تقوم بتسجيل حساب جديد ثم تقوم بادخال الهاشتاق الذي ترغب بسحب البيانات منه وهو يقوم بسحب عدد معين من التغريدات كل 15 ثانية وهذه أيضَا من القيود في تويتر. إضافة إلى أنه يسمح لك بسحب 2500 تغريدة بشكل مجاني ل 3 هاشتاقات ومن ثم ستضطر إلى ترقية حسابك للحصول على عدد أكبر من التغريدات.</div>

## <div dir="rtl"> خطوات استخدم الموقع </div>

<div dir="rtl"> 1. ستحتاج الى ربط حسابك في Netlytic مع حسابك في تويتر </div>
<br>
<div dir="rtl"> 2. بعد القيام بعمليه الربط اتجه الى New Dataset Tab </div>
<br>
<div dir="rtl"> 3. اكتب اسم الداتاسيت التي ستقوم بتجميعها ثم اضغط على import. بامكانك انشاء  search query من البحث المتقدم في تويتر واستخدامه في Netlytic 
ملاحظه: تحديد التاريخ في Netlytic قد لا يعمل حيث ان تويتر يجمع التغريدات لاخر 7 ايام
</div> 
<br>
<div dir="rtl"> 4.  انتظر لحين تنتهي المهمه حيث ستظهر الرساله The process is complete. ستجد البيانات في  My Datasets tab </div> 
<br>
<div dir="rtl"> 5.  في هذا الموقع العديد من الخصائص المختلفه، بامكانك تصدير البيانات او استخدام التحليلات الموجوده في الموقع مثل Text Analysis and Network Analysis </div> 
<br>

## <div dir="rtl"> باستخدام اداة NodeXL </div>[NodeXL](http://nodexl.codeplex.com/)
![](https://www.smrfoundation.org/wp-content/uploads/2009/06/NodeXL-Screenshot-US-Senate.jpg)
<div dir="rtl"> إضافة  NodeXL على برنامج مايكروسوفت اكسل تسمح لك بسحب 2000 تغريدة لكل هاشتاق وهي عملية وسهلة الاستخدام.  </div>

## <div dir="rtl"> باستخدام اداة Tweet Archivist </div>[Tweet Archivist](https://www.tweetarchivist.com/archivist-desktop/)
![](https://www.technorms.com/assets/seven27.jpg)

<div dir="rtl"> أداة Tweet Archivist وهي عبارة عن أداة يتم تحميلها كبرنامج مستقل على جهاز الكمبيوتر تستطيع من خلالها أيضًا البحث عن هاشتاقات أو كلمات مفتاحية معينة ومن ثم تصدير البيانات كملفات اكسل. </div>
