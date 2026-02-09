// # C-ATM-S-MULASYONU
// C++ Dilinde Visual Studio Aracılıgı ile ATM SİMULASYONU TANIMLANMISTIR.ATMDEN YAPAMADIGIMIZ BAZI ISLEMLER ICIN DE MOBIL BANKACILIK SISTEMİ DÜŞÜNÜLÜREK HAREKET EDİLMİŞTİR.

   #include <stdio.h>
#include <locale.h>

int main() {
    
    setlocale(LC_ALL, "Turkish");

    int secim, islem, altsecim, altfatura, altbasvuru, tokiodemesi, altdiger;
    int yenisif, eskisif = 1234; // Varsayılan şifre
    int yatirim, altin, doviz, tutar;
    int bakiye = 5000; // Başlangıç bakiyesi 
    char adsoyad[30];
    int kimlikno, telno, Dogumtarihi;
    int devam = 1;

    do {
        printf("\n******************************************\n");
        printf("* DORUK BANK ATM'YE HOSGELDINIZ   *\n");
        printf("******************************************\n");
        printf("1. KARTLI ISLEM\n");
        printf("2. KARTSIZ ISLEM\n");
        printf("3. YENI KAYIT (MUSTERI OL)\n");
        printf("4. CIKIS\n");
        printf("Seciminiz: ");
        scanf("%d", &secim);

        if (secim == 4) {
            devam = 0;
            printf("Iyi gunler dileriz...\n");
            break;
        }

        if (secim == 3) {
            printf("\n--- YENI KAYIT FORMU ---\n");
            printf("AD SOYAD: ");
            scanf(" %[^\n]s", adsoyad);
            printf("TC KIMLIK NO: ");
            scanf("%d", &kimlikno);
            printf("TELEFON: ");
            scanf("%d", &telno);
            printf("DOGUM YILI (Orn: 1995): ");
            scanf("%d", &Dogumtarihi);

            if (2024 - Dogumtarihi < 18) {
                printf("\nUYARI: 18 yasindan kucukler uye olamaz!\n");
            } else {
                printf("\nKAYIT BASARILI! Sayin %s, aramiza hosgeldiniz.\n", adsoyad);
            }
        } 
        else if (secim == 1 || secim == 2) {
            if (secim == 1) {
                printf("\nSIFRE GIRINIZ: ");
                scanf("%d", &eskisif);
            } else {
                printf("\nTELEFON NUMARANIZI GIRINIZ: ");
                scanf("%d", &telno);
            }

            printf("\n--- ISLEM MENUSU ---\n");
            printf("1. Para Cekme\n2. Para Yatirma\n3. Kredi Karti Borcu\n4. Fatura Odemeleri\n");
            printf("5. Basvurular\n6. Diger Islemler\n7. IPTAL\n");
            printf("Isleminiz: ");
            scanf("%d", &islem);

            switch (islem) {
                case 1:
                    printf("\nBakiyeniz: %d TL. Cekilecek Tutar: ", bakiye);
                    scanf("%d", &tutar);
                    if (tutar > bakiye) printf("HATA: Yetersiz bakiye!\n");
                    else {
                        bakiye -= tutar;
                        printf("Islem basarili. Kalan: %d TL\n", bakiye);
                    }
                    break;

                case 2:
                    printf("\nYatirilacak Tutar: ");
                    scanf("%d", &tutar);
                    bakiye += tutar;
                    printf("Yeni bakiyeniz: %d TL\n", bakiye);
                    break;

                case 3:
                    printf("\nOdenecek Borc Tutari: ");
                    scanf("%d", &tutar);
                    if (tutar <= bakiye) {
                        bakiye -= tutar;
                        printf("Borc odendi. Kalan bakiye: %d TL\n", bakiye);
                    } else printf("Bakiye yetersiz!\n");
                    break;

                case 4:
                    printf("\n1. HGS\n2. Fatura\nSecim: ");
                    scanf("%d", &altsecim);
                    if (altsecim == 1) {
                        printf("HGS Yukleme Tutari: ");
                        scanf("%d", &tutar);
                    } else {
                        printf("1. Elektrik\n2. Dogalgaz\n3. Su\nSecim: ");
                        scanf("%d", &altfatura);
                        printf("Fatura tutarini giriniz: ");
                        scanf("%d", &tutar);
                    }
                    printf("Odeme islemi alinmistir.\n");
                    break;

                case 5:
                    printf("\n1. Acik Lise\n2. TOKI/SGK\n3. YKS/KPSS\nSecim: ");
                    scanf("%d", &altbasvuru);
                    printf("Islem ucretini hazneye yerlestiriniz.\n");
                    break;

                case 6:
                    printf("\n1. Sifre Degistir\n2. Yatirim Islemleri\nSecim: ");
                    scanf("%d", &altdiger);
                    if (altdiger == 1) {
                        printf("Yeni sifre: ");
                        scanf("%d", &yenisif);
                        printf("Sifreniz guncellendi.\n");
                    } else {
                        printf("1. Altin\n2. Doviz\nSecim: ");
                        scanf("%d", &yatirim);
                        printf("Islem tutarini giriniz: ");
                        scanf("%d", &tutar);
                    }
                    break;

                case 7:
                    printf("Islem iptal edildi.\n");
                    break;
            }
        }
    } while (devam);

    return 0;
}
