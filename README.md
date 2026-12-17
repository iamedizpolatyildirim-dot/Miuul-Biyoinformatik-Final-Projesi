# Miuul Biyoinformatik Bootcamp Final Projesi - Senaryo 1 (Trio Varyant Analizi)

## Proje Özeti
Bu projede, otozomal resesif kalıtım modeli izleyen bir aile üçlüsünün (Baba, Anne ve Çocuk/Proband) 8. kromozom (GRCh37/hg19) hizalanmış dizileme verileri (BAM) üzerinde kalite kontrolü, varyant çağırma, filtreleme, anotasyon ve klinik yorumlama analizleri Google Colab (komut satırı / Jupyter Notebook) ortamında gerçekleştirilmiştir.

## Kullanılan Araçlar ve Veritabanları
- **Komut Satırı Araçları:** `samtools` (v1.13+), `bcftools` (v1.13+), `SnpEff` (hg19)
- **Görselleştirme:** Integrative Genomics Viewer (IGV Web - GRCh37/hg19)
- **Klinik ve Popülasyon Veritabanları:** ClinVar, gnomAD, OMIM, Ensembl VEP, Varsome / Franklin (ACMG Sınıflandırması)

## Analiz İş Akışı
1. **Kalite Kontrol ve Ön İşleme:** Ham BAM dosyalarına `samtools flagstat` uygulanmış; MAPQ >= 20 ve uygun eşleşme (`-f 2`) filtreleri sonrası `fixmate` ve `markdup -r` adımlarıyla PCR duplikatları temizlenerek indeksleme (`.bai`) yapılmıştır.
2. **Trio Varyant Çağırma ve Filtreleme:** `bcftools mpileup` ve `bcftools call` ile üç birey için ortak VCF oluşturulmuş; derinlik (`DP >= 10`) ve kalite (`QUAL >= 30`) filtreleri uygulanmıştır.
3. **Anotasyon ve Kalıtım Modeli (Otozomal Resesif) Filtrelemesi:** Varyantlar `SnpEff` (hg19) ile anotasyonlanmış; ebeveynlerin heterozigot taşıyıcı (`0/1`), etkilenen çocuğun ise homozigot mutant (`1/1`) olduğu ve protein düzeyinde `HIGH` veya `MODERATE` etkiye sahip aday varyantlar ayrıştırılmıştır.
4. **Klinik Önceliklendirme ve IGV Doğrulaması:** Uygulanan filtreler sonrasında `chr8` üzerinde bilinen klasik kemik genlerinde (`CA2`, `TNFRSF11B`) kriterleri sağlayan varyant saptanmamış; yalnızca ***MYOM2*** genindeki `chr8:2048831 A>G` (`p.Asn869Ser`) varyantı belirlenmiştir. Klasik bir osteopetroz geni olmaması nedeniyle `VUS` (PP1) olarak sınıflandırılmış ve IGV üzerinde okuma desteği görsel olarak doğrulanmıştır.

## Depo İçeriği
- `Klinik_Rapor.pdf`: Klinik vaka değerlendirme raporu ve IGV doğrulama görseli.
- `Untitled4.ipynb`: Analiz süresince çalıştırılan tüm terminal ve Python komutları.
- `igv-app.png`: `chr8:2048831` (*MYOM2*) lokusuna ait IGV trio hizalama görüntüsü.
- `ham_flagstat_ozet.txt` & `temiz_flagstat_ozet.txt`: Filtreleme öncesi ve sonrası hizalama istatistikleri.
- `varyant_sayilari.txt`, `ornek_10_varyant.txt`, `vcf_header.txt`: VCF özet ve üst bilgi çıktıları.
- `trio_filt_indir.vcf.gz` & `aday_varyantlar.vcf`: Filtrelenmiş trio VCF ve otozomal resesif aday varyant dosyaları.
