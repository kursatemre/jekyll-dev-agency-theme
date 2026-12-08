---
layout: case-study
title: "Balık Cepte: Yapay Zekâlı Balıkçılık Uygulaması"
client: "Balık Cepte (OrionSoft ürünü)"
category: "Mobil Uygulama"
tags: [React Native, Expo, Next.js, Claude AI, Cloudflare, RevenueCat, iOS, Android]
date: 2026-03-28
last_modified_at: 2026-12-08
featured_image: "https://i.hizliresim.com/iax850q.png"
project_url: "https://balikcepte.app/"
excerpt: "OrionSoft'un kendi geliştirip yayınladığı, yapay zekâ destekli balıkçılık uygulaması. 28 Mart 2026'da yayına çıktı; 15.000'i aşkın kullanıcıya ulaştı ve App Store Türkiye Spor kategorisinde ilk 20'ye girdi."
results:
  - value: "15.000+"
    label: "Kullanıcı (Aralık 2026)"
  - value: "İlk 20"
    label: "App Store Türkiye, Spor kategorisi"
  - value: "~%67"
    label: "Yapay zekâ maliyetinde düşüş"
technologies:
  - Expo / React Native
  - Next.js
  - Claude Sonnet (Anthropic API)
  - Cloudflare Workers
  - RevenueCat
  - Open-Meteo API
  - EAS Build
description: "OrionSoft'un yapay zekâ destekli balıkçılık uygulaması: 15.000'i aşkın kullanıcı, App Store Türkiye Spor kategorisinde ilk 20, iOS ve Android."
---

## Proje Özeti

Balık Cepte, kıyı balıkçıları için geliştirdiğimiz yapay zekâ destekli bir balıkçılık uygulaması. Bir müşteri projesi değil, OrionSoft'un kendi ürünü: fikirden tasarıma, geliştirmeden mağaza yayınına, kullanıcı kazanımından gelir modeline kadar her adımı biz yürüttük.

Uygulama; seçilen mera için hava, deniz, basınç ve solunar verilerini birleştirerek saat saat av skoru üretiyor ve Claude ile kişiselleştirilmiş av tahmini sunuyor. 28 Mart 2026'da yayına çıktı, iOS ve Android'de kullanılıyor ve Aralık 2026 itibarıyla 15.000'i aşkın kullanıcıya ulaştı.

## Zorluk

- **Genel tavsiye değil, kişisel tahmin:** Balıkçılar "bugün balık var mı?" sorusuna kendi meraları için cevap istiyor.
- **Yapay zekâ maliyeti:** Her tahmin bir dil modeli çağrısı demek; kullanıcı sayısı arttıkça maliyet hızla büyüyebiliyordu.
- **Kullanıcıyı tutmak:** İlk analizler, kullanıcıların büyük kısmının ilk merasını hiç eklemediğini gösterdi.
- **Küçük ekiple iki mağaza:** iOS ve Android'i aynı kod tabanından, düzenli güncellemelerle yürütmek.

## Çözüm

### Yapay zekâ tahmin motoru

Claude Sonnet ile çalışan tahmin sistemi; solunar periyotları, basınç trendini, rüzgârı, dalgayı ve su sıcaklığını birleştirip günün her saati için 0–100 arası bir av skoru ve açıklamalı tahmin üretiyor. Kullanıcının kendi av kayıtları da tahmine dahil ediliyor. İstem önbellekleme (prompt caching) ve model seçimi optimizasyonuyla tahmin başına yapay zekâ maliyetini yaklaşık %67 düşürdük.

### Veriyle sadeleşen ürün

SQL analizleri, uzun bir kayıt sürecinin kullanıcıyı kaybettirdiğini gösterince 7 adımlı karşılama akışını kısalttık; ana ekranı skor kartı, harita ve yapay zekâ tahmin butonuna indirdik.

### Altyapı

Uygulama Expo / React Native ile tek kod tabanından iOS ve Android'e çıkıyor. Arka uç ve veri Cloudflare üzerinde çalışıyor. Abonelikler RevenueCat ile App Store ve Google Play üzerinden yönetiliyor. Kullanıcı ve gelir metrikleri, erişimi kısıtlı bir yönetim panelinden izleniyor.

### Web sitesi ve SEO

[balikcepte.app](https://balikcepte.app/), Next.js ile geliştirilip Cloudflare'de yayınlanan, tür ve bölge rehberleriyle büyüyen bir içerik sitesi. Rehber sayfaları yayından sonraki iki hafta içinde Google dizinine girdi ve aramalarda gösterim almaya başladı.

## Özellikler

- Saat saat av skoru ve 7 günlük görünüm
- Claude ile yapay zekâ av tahmini ve yapay zekâ sohbet rehberi
- Harita, mera kaydı ve ısı haritası
- Fotoğraftan otomatik doldurulan av kaydı ve takım kaydı
- Koşullara göre yem ve sahte önerileri
- Topluluk av akışı, puanlar, liderlik tabloları ve yarışmalar
- Yüksek skor saatlerinde anlık bildirim
- Yasal av boyu ve av yasağı uyarıları
- Abonelik ve tahmin paketleri

## Sonuçlar

- 28 Mart 2026'da yayına çıktı; Aralık 2026 itibarıyla 15.000'i aşkın kullanıcı
- App Store Türkiye Spor kategorisinde ilk 20
- iOS ve Android'de yayında, abonelik modeliyle gelir üretiyor
- Yapay zekâ maliyetinde yaklaşık %67 düşüş

Bu proje, müşterilerimize sunduğumuz [mobil uygulama ve özel yazılım](/izmir-yazilim-firmasi/) hizmetinin en somut örneği: aynı yaklaşımla sizin ürününüzü de fikirden mağazaya taşıyabiliriz.

## Mağaza Linkleri

- **App Store**: https://apps.apple.com/tr/app/balik-cepte/id6765955082
- **Google Play**: https://play.google.com/store/apps/details?id=com.balikcepte.app
- **Web**: https://balikcepte.app/
