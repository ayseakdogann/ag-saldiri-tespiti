Ağ Saldırısı Tespiti (BMT426 Görüntü İşleme)

CICIDS2017 akışları RGB, GAF ve RP görüntülerine dönüştürülüp CNN ve adaptif füzyonla sınıflandırılır.

.ipynb dosyası: veri hazırlama, görüntü üretimi ve eğitim (Google Colab, T4 GPU)
pencere_listesi.csv: her pencerenin sınıfı ve bölümü (eğitim/doğrulama/test)
Veri seti: https://www.unb.ca/cic/datasets/ids-2017.html (GeneratedLabelledFlows.zip)

İkili sınıflandırma için eğitim hücresinde IKILI = True yapılır.

RP eşiği ε = 0,01, {0,01; 0,05; 0,10; 0,20} adayları arasından doğrulama Macro F1 sonucuna göre seçilmiştir (ilgili hücre görüntü üretiminden önce).
