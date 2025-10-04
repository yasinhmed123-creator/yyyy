# دليل النشر والاستضافة - موقع الإعلانات المبوبة

## 📋 قائمة التحقق قبل النشر

### ✅ الملفات المطلوبة
- [ ] جميع ملفات HTML (index.html, used-internet-parts.html, admin.html, إلخ)
- [ ] مجلد css/ مع جميع ملفات الأنماط
- [ ] مجلد js/ مع جميع ملفات JavaScript
- [ ] ملف manifest.json للـ PWA
- [ ] ملف sw.js للـ Service Worker
- [ ] ملف robots.txt
- [ ] ملف sitemap.xml
- [ ] ملف .htaccess للإعدادات

### ✅ التحقق من الروابط
- [ ] تحديث جميع الروابط في manifest.json
- [ ] تحديث الروابط في sitemap.xml
- [ ] التأكد من صحة الروابط الداخلية
- [ ] فحص روابط الصور والأيقونات

## 🌐 خيارات الاستضافة

### 1. الاستضافة المشتركة (Shared Hosting)

#### المتطلبات:
- دعم HTML5, CSS3, JavaScript
- دعم .htaccess
- مساحة تخزين: 100MB على الأقل
- عرض نطاق: 1GB شهرياً على الأقل

#### خطوات النشر:
1. **رفع الملفات:**
   ```
   - فك ضغط ملف nh-website-ready.zip
   - ارفع جميع الملفات إلى مجلد public_html
   - تأكد من رفع ملف .htaccess
   ```

2. **تحديث الإعدادات:**
   ```
   - غير "your-domain.com" في manifest.json إلى نطاقك
   - حدث الروابط في sitemap.xml
   - اختبر الموقع
   ```

#### مقدمي الخدمة المقترحين:
- Hostinger
- Namecheap
- SiteGround
- Bluehost

### 2. استضافة VPS/Dedicated

#### المتطلبات:
- Ubuntu 20.04+ أو CentOS 8+
- Apache 2.4+ أو Nginx 1.18+
- SSL Certificate
- 1GB RAM على الأقل

#### إعداد Apache:
```bash
# تثبيت Apache
sudo apt update
sudo apt install apache2

# تفعيل الوحدات المطلوبة
sudo a2enmod rewrite
sudo a2enmod deflate
sudo a2enmod headers

# إعادة تشغيل Apache
sudo systemctl restart apache2
```

#### إعداد Nginx:
```nginx
server {
    listen 80;
    server_name your-domain.com;
    root /var/www/html;
    index index.html;

    # تفعيل الضغط
    gzip on;
    gzip_types text/css application/javascript text/javascript;

    # إعدادات الأمان
    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-Content-Type-Options "nosniff";
    add_header X-XSS-Protection "1; mode=block";

    location / {
        try_files $uri $uri/ $uri.html =404;
    }
}
```

### 3. الاستضافة السحابية

#### Netlify:
1. **الربط بـ Git:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin YOUR_REPO_URL
   git push -u origin main
   ```

2. **إعدادات النشر:**
   - Build command: (اتركه فارغاً)
   - Publish directory: `/`
   - Environment variables: (حسب الحاجة)

3. **ملف _redirects:**
   ```
   /admin/* /admin.html 200
   /search/* /search.html 200
   /parts/* /used-internet-parts.html 200
   ```

#### Vercel:
1. **تثبيت Vercel CLI:**
   ```bash
   npm i -g vercel
   ```

2. **النشر:**
   ```bash
   vercel --prod
   ```

3. **ملف vercel.json:**
   ```json
   {
     "rewrites": [
       { "source": "/admin/(.*)", "destination": "/admin.html" },
       { "source": "/search/(.*)", "destination": "/search.html" }
     ]
   }
   ```

## 🔧 إعدادات ما بعد النشر

### 1. Google Analytics (اختياري)
```html
<!-- أضف في <head> لجميع الصفحات -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

### 2. Google Maps API
1. احصل على API key من Google Cloud Console
2. فعل الخدمات التالية:
   - Maps JavaScript API
   - Geocoding API
   - Places API

3. أضف المفتاح في `maps-integration.js`:
```javascript
const GOOGLE_MAPS_API_KEY = 'YOUR_API_KEY_HERE';
```

### 3. إعداد HTTPS
```bash
# باستخدام Let's Encrypt
sudo apt install certbot python3-certbot-apache
sudo certbot --apache -d your-domain.com
```

## 🔍 اختبار الموقع

### اختبارات الأداء:
- [ ] Google PageSpeed Insights
- [ ] GTmetrix
- [ ] WebPageTest
- [ ] Lighthouse

### اختبارات الوظائف:
- [ ] تحميل الصفحة الرئيسية
- [ ] البحث والفلترة
- [ ] إضافة إعلان جديد
- [ ] تسجيل الدخول/التسجيل
- [ ] الميزات المحمولة
- [ ] PWA functionality

### اختبارات التوافق:
- [ ] Chrome
- [ ] Firefox
- [ ] Safari
- [ ] Edge
- [ ] الهواتف المحمولة

## 🛡️ الأمان

### إعدادات الأمان الأساسية:
```apache
# في .htaccess
Header always set X-Frame-Options "SAMEORIGIN"
Header always set X-Content-Type-Options "nosniff"
Header always set X-XSS-Protection "1; mode=block"
Header always set Referrer-Policy "strict-origin-when-cross-origin"
```

### حماية الملفات الحساسة:
```apache
<Files ~ "^\.">
    Order allow,deny
    Deny from all
</Files>

<Files ~ "\.json$">
    Order allow,deny
    Deny from all
</Files>
```

## 📊 مراقبة الأداء

### أدوات المراقبة:
- Google Search Console
- Google Analytics
- Uptime monitoring
- Error logging

### مؤشرات الأداء المهمة:
- وقت تحميل الصفحة (< 3 ثواني)
- First Contentful Paint (< 1.8 ثانية)
- Largest Contentful Paint (< 2.5 ثانية)
- Cumulative Layout Shift (< 0.1)

## 🔄 الصيانة والتحديثات

### مهام شهرية:
- [ ] فحص الروابط المكسورة
- [ ] تحديث المحتوى
- [ ] مراجعة الأمان
- [ ] نسخ احتياطي

### مهام ربع سنوية:
- [ ] تحديث التبعيات
- [ ] مراجعة الأداء
- [ ] اختبار التوافق
- [ ] تحسين SEO

## 📞 الدعم والمساعدة

### مشاكل شائعة وحلولها:

#### الموقع لا يعمل:
1. تحقق من رفع جميع الملفات
2. تأكد من صحة أذونات الملفات (644 للملفات، 755 للمجلدات)
3. فحص سجلات الأخطاء

#### الصور لا تظهر:
1. تحقق من مسارات الصور
2. تأكد من رفع مجلد images/
3. فحص أذونات الملفات

#### الميزات المتقدمة لا تعمل:
1. تأكد من تفعيل JavaScript
2. فحص وحدة التحكم للأخطاء
3. تحقق من HTTPS للميزات الجغرافية

### معلومات الاتصال:
- البريد الإلكتروني: support@your-domain.com
- الهاتف: +966-XX-XXX-XXXX
- ساعات الدعم: 9 صباحاً - 6 مساءً

---

**ملاحظة مهمة:** تأكد من اختبار جميع الميزات بعد النشر والتأكد من عمل الموقع بشكل صحيح على جميع الأجهزة والمتصفحات.