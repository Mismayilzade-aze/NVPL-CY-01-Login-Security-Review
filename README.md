# NVPL-CY-01: Login Security Review

**Müəllif:** Murad İsmayılzadə  
**Sahə:** Cybersecurity (Junior)  
**Layihə Kodu:** NVPL-CY-01  

---

## 1. Layihənin Məqsədi və Test Mühiti

Bu repozitori **NV ProjectLab** qəbul tapşırığı çərçivəsində hazırlanmış veb tətbiqinin autentifikasiya (`POST /login`) mexanizminin təhlükəsizlik auditini, risk qiymətləndirməsini və remediya (düzəliş) kodlarını əhatə edir.

* **Lokal Test Mühiti:** Python 3, Flask, SQLite3
* **Analiz Alətləri:** Burp Suite Community Edition, Brauzer DevTools, SQLite3 CLI
* **Etik Qeyd:** Bütün sınaqlar yalnız lokal mühitdə yaradılmış izolyasiya olunmuş `vulnerable_app` üzərində icra edilmişdir.

---

## 2. Repozitori Strukturu

```text
NVPL-CY-01-Login-Security-Review/
├── README.md                         # Layihənin icmalı və düşünmə hissəsinin cavabı
├── MuradIsmayilzade_NVPL_Cyber.pdf   # Tam texniki audit hesabatı
├── vulnerable_app/
│   └── app.py                        # Zəiflikləri ehtiva edən ilkin login tətbiqi
├── patched_app/
│   └── app.py                        # Bütün zəiflikləri aradan qaldırılmış versiya
└── screenshots/                      # Lokal sınaq sübutları (PoC)
    ├── 01_sqli_bypass.png
    ├── 02_plaintext_db.png
    ├── 03_bruteforce_burp.png
    └── 04_user_enum.png
```

---

## 3. Aşkarlanmış Zəifliklərin Xülasəsi

| ID | Zəiflik | Risk Səviyyəsi | CVSS v3.1 | OWASP Top 10 | Həll Yolu |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **FINDING #01** | Authentication Bypass via SQL Injection | **Critical** | 9.8 | A03:2021 – Injection | Parameterized Queries (`?` placeholder) |
| **FINDING #02** | Şifrələrin Plaintext Saxlanılması | **High** | 7.5 | A02:2021 – Cryptographic Failures | `bcrypt` hashing + salt |
| **FINDING #03** | Brute-Force Məhdudiyyətinin Olmaması | **Medium** | 6.5 | A07:2021 – Auth Failures | Rate limiting + Progressive Delay |
| **FINDING #04** | User Enumeration (Detallı Xəta Mesajları) | **Low** | 3.7 | A07:2021 – Auth Failures | Vahid (generic) xəta mesajı |

---

## 4. Düşünmə Hissəsi: Brute-Force Qarşısının Alınması (Real İstifadəçini Bloklamadan)

**Sual:** *Hücumçu bir hesaba dəqiqədə 1000 şifrə yoxlayırsa, bunun qarşısını necə alardınız, özü də şifrəni 2 dəfə səhv yazan real istifadəçini bloklamadan?*

**Həll Strategiyası:**
Hesabı tam kilidləmək (*Hard Account Lockout*) real istifadəçilər üçün xidmətdən imtina (DoS) yaradır. Bunun əvəzinə çoxqatlı və adaptiv müdafiə mexanizmi tətbiq edilir:

1. **Eksponensial Gecikmə (Progressive Delay / Tarpitting):** İlk 2-3 uğursuz cəhddə heç bir maneə olmur. 3-cü cəhddən sonra hər uğursuz sorğuya server tərəfindən artan cavab gecikməsi (`2s -> 4s -> 8s -> 16s`) əlavə edilir. Bu, real istifadəçini bloklamır, lakin dəqiqədə 1000 sorğu göndərən botun sürətini dəqiqədə 4-5 sorğuya salır.
2. **Hibrid Rate Limiting (IP + Username):** Redis üzərindən həm IP ünvanı, həm də hədəf `username` üzrə sürüşən pəncərə (Sliding Window) sayğacı tətbiq olunur. Hücumçu proxy/botnet ilə IP dəyişsə belə, hesab üzrə limit işə düşür.
3. **Adaptiv CAPTCHA / Proof-of-Work:** 3-cü uğursuz cəhddən sonra sessiya üçün CAPTCHA aktivləşir. Real istifadəçi ilk 2 cəhddə bunu görmür, 3-cüdə isə asanlıqla keçir; avtomatlaşdırılmış skript isə dayanır.
4. **Etibarlı Cihaz Tokeni (Trusted Device Cookie):** Əvvəllər uğurla daxil olmuş cihazlara imzalanmış (`HttpOnly`, `Secure`) token verilir və həmin cihazdan gələn cəhdlərə daha yumşaq limit tətbiq edilir.

---

## 5. Lokal İşə Salma Təlimatı

```bash
pip install flask bcrypt
python patched_app/app.py
```
