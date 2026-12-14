# `train_test_split` ile Veri Setini Eğitim ve Test Olarak Ayırma

## Nerede karşılaştım?
Makine öğrenmesi dersi için Telekomünikasyon Müşteri Kaybı (Telco Customer Churn) projesi geliştirip modeli eğitmeye hazırlanırken karşılaştım. İlk başta veriyi neden tek seferde modele verip eğitmediğimizi ve `random_state` değerine neden neredeyse herkesin `42` yazdığını merak etmiştim.

## Ne öğrendim?
Modelin elindeki veriyi ezberleyip ezberlemediğini (overfitting) fark edebilmek ve daha önce hiç görmediği yeni verilerdeki gerçek performansını ölçebilmek için veri setini eğitim ve test olarak ikiye ayırıyoruz; model eğitim setinde çok iyi sonuç verip test setinde kötü çıkıyorsa ezberlemiş demektir. `test_size` parametresiyle verinin yüzde kaçının test için kenara ayrılacağını belirliyoruz. `random_state` parametresi rastgele bölme işlemini sabitleyerek kodu her çalıştırdığımızda birebir aynı ayrımın yapılmasını sağlıyor; `42` sayısının teknik bir anlamı yok, sabit kalması şartıyla herhangi bir sayı yazılabilir ancak *Otostopçunun Galaksi Rehberi* kitabına gönderme yapan bir yazılımcı şakası olarak yaygınlaşmış. Bunu sonradan öğrendim: `stratify=y` parametresi de müşteri kaybı olan ve olmayanların oranını hem eğitim hem de test setinde orijinal veriyle aynı tutmaya yarıyor.

## Örnek
```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)
```

## Kaynak
[scikit-learn train_test_split Dokümantasyonu](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.train_test_split.html)
