QX Signal Assistant — Prototype 0.1

یہ صرف ابتدائی Android Studio project ہے۔ اس ورژن میں floating panel دکھانے اور چھپانے کا بنیادی ڈھانچہ ہے۔

اہم:
- یہ ابھی QX Broker کی screen نہیں پڑھتا۔
- یہ حقیقی BUY/SELL signals نہیں دیتا؛ WAIT صرف demo label ہے۔
- کسی broker login، password یا payment کی ضرورت نہیں۔
- حقیقی chart analysis شامل کرنے سے پہلے Android MediaProjection کی واضح اجازت، محفوظ image processing، اور demo-account testing درکار ہوگی۔

APK بنانے کے لیے:
1) Android Studio میں یہ project کھولیں۔
2) Gradle sync مکمل کریں۔
3) Build > Build APK(s) منتخب کریں۔
4) اپنے فون میں APK صرف اسی صورت install کریں جب آپ source/build پر اعتماد کرتے ہوں۔

اگلا مرحلہ:
User-consented screen capture شامل کرنا، chart area کو identify کرنا، اور RSI/EMA جیسے indicators کو معتبر price data سے calculate کرنا۔ صرف screenshot سے ہر broker chart کی درست reading کی ضمانت نہیں دی جا سکتی۔
