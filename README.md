# FortiGate VM على VirtualBox - دليل كامل للتثبيت والتشغيل

هذا الدليل مخصص لإنشاء **مختبر FortiGate VM كامل** على VirtualBox للتعلم العملي على الجدار الناري، VPN، وميزات FortiGate.

---

## 1️⃣ المتطلبات الأساسية

* جهاز كمبيوتر 64-bit مع VirtualBox مثبت.
* نسخة **FGT_VM64_KVM-v*.*.*.*-build3596-FORTINET.out.kvm.zip** من Fortinet.
* qemu-img مثبت (لتحويل QCOW2 إلى VDI).
* حد أدنى موارد:

  * CPU: 2 vCPU
  * RAM: 4GB
  * Disk: 8GB
* اتصال إنترنت لتحديث VM إذا لزم.

---

## 2️⃣ فك الضغط وتحويل القرص

1. فك الضغط عن الملف الذي تم تحميله:

```bash
unzip FGT_VM64_KVM-v7.6.4.F-build3596-FORTINET.out.kvm.zip
```

2. ستجد ملف بصيغة QCOW2، حوله إلى VDI لتشغيله في VirtualBox:

```bash
qemu-img convert -O vdi fortios.qcow2 fortios.vdi
```

---

## 3️⃣ إنشاء VM في VirtualBox

1. افتح VirtualBox → اضغط **New**
2. أدخل اسم VM: `FortiGate`
3. Type: Linux  |  Version: Other 64-bit
4. CPU: 2 cores  |  RAM: 4096MB
5. Hard Disk: استخدم ملف `fortios.vdi` الموجود
6. اضبط الشبكات:

   * Adapter 1 (WAN): NAT أو Bridged
   * Adapter 2 (LAN): Internal Network (سمّه `intnet`)

---

## 4️⃣ تشغيل FortiGate لأول مرة

1. شغّل VM → ستظهر شاشة CLI سوداء
2. تسجيل الدخول:

```
Username: admin
Password: (اضغط Enter)
```

3. تعيين كلمة مرور جديدة:

```bash
config system admin
edit admin
set password StrongPassword123
next
end
```

---

## 5️⃣ ضبط الشبكة الأساسية

1. ضبط IP للـ LAN:

```bash
config system interface
edit port2
set ip 192.168.1.99/24
set allowaccess ping http https ssh
next
end
```

2. الأجهزة الأخرى (Windows/Linux VM) → واجهة شبكة على `Internal Network intnet`، وGateway = `192.168.1.99`

---

## 6️⃣ الوصول إلى واجهة GUI

* افتح متصفح من أي جهاز على الشبكة الداخلية:

```
https://192.168.1.99
```

* سجل دخول باستخدام admin + كلمة المرور الجديدة
* الآن يمكنك إدارة Firewall rules، NAT، VPN، Web filter، IPS، إلخ.

---

## 7️⃣ إضافة أجهزة عميلة (Clients)

* أنشئ VM Windows/ Linux إضافية → اربطها بـ `Internal Network intnet`
* ضع Gateway = `192.168.1.99`
* الأجهزة الآن تتصل بالإنترنت عبر FortiGate VM

---

## 8️⃣ نصائح إضافية

* لتشغيل FortiGate تلقائيًا مع تشغيل VirtualBox → ضع VM على **Start with host OS**
* يمكنك إنشاء Snapshot بعد أول إعداد → الرجوع إليه بسرعة عند التجربة.
* تحديث FortiGate عبر CLI أو GUI إذا توفر الإنترنت على الـ WAN.

---

## 9️⃣ خلاصة

الآن لديك مختبر FortiGate كامل على VirtualBox:

* FortiGate VM (FGT) → جدار ناري + VPN + IPS + Web Filter
* جهاز Client متصل داخليًا لتجربة الشبكة
* إمكانية التعلم على جميع ميزات FortiGate بدون الحاجة لسيرفر حقيقي أو اشتراك سحابي.

---

تم إعداد هذا الدليل خصيصًا للتعلم العملي الآمن على VirtualBox.
