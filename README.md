# University Campus Network Design & Simulation (Cisco Packet Tracer)
# تصميم ومحاكاة شبكة حرم جامعي متكاملة باستخدام Cisco Packet Tracer

A scalable, hierarchical **University Campus Network** designed and simulated in **Cisco Packet Tracer**. The network segments traffic across three academic and administrative departments (**Students, Faculty, and Administration**) using **IEEE 802.1Q VLANs**, implements **Router-on-a-Stick Inter-VLAN Routing**, deploys automated network services (**DHCP, DNS, HTTP**), and analyzes **OSI Model PDU encapsulation/decapsulation** and layer-by-layer troubleshooting.

شبكة حرم جامعي هرمية قابلة للتوسع تم تصميمها ومحاكاتها باستخدام برنامج **Cisco Packet Tracer**. تقوم الشبكة بعزل وتنظيم حركة البيانات بين ثلاثة أقسام رئيسية (**الطلاب، أعضاء هيئة التدريس، والإدارة**) باستخدام تقنية **VLANs**، وتفعيل التوجيه بين الشبكات عبر **Router-on-a-Stick**، وتشغيل خدمات الشبكة الأساسية (**DHCP, DNS, HTTP**)، مع تحليل مسار حزم البيانات (**PDU**) عبر طبقات نموذج **OSI** واستراتيجيات استكشاف الأخطاء وإصلاحها.

---

## Video Demonstration | فيديو الشرح والتشغيل

- **YouTube Walkthrough:** [Watch Campus Network Simulation & OSI PDU Analysis](https://youtu.be/seNIft0mURU)

---

## Network Architecture & Hardware | معمارية الشبكة والأجهزة المستخدمة

- **Core Routing Layer:** `1 × Cisco ISR4331 Router` acting as the central default gateway and performing Inter-VLAN routing via sub-interfaces (`dot1Q`).  
  **طبقة التوجيه الرئيسية:** موجه **Cisco ISR4331** يعمل كبوابة افتراضية وينفذ التوجيه بين الشبكات الفرعية.
- **Distribution / Core Switching:** `1 × Cisco Catalyst 2960 Core Switch` aggregating trunk links from departmental switches.  
  **التبديل المركزي:** مبدل **Cisco 2960** يربط الموجه الرئيسي بمبدلات الأقسام عبر منافذ Trunk.
- **Access Layer:** `3 × Cisco Catalyst 2960 Access Switches` dedicated to **Students (VLAN 10)**, **Faculty (VLAN 20)**, and **Administration (VLAN 30)**.  
  **طبقة الوصول:** ثلاثة مبدلات **Cisco 2960** مخصصة لعزل أجهزة كل قسم في شبكة افتراضية مستقلة.
- **Network Services Server:** Dedicated server hosting **DHCP**, **DNS**, and **HTTP** web services.  
  **خادم خدمات الشبكة:** خادم مخصص لتوزيع عناوين IP تلقائياً واستضافة خدمات الأسماء والويب.

---

## IP Addressing & VLAN Scheme | مخطط العنونة والشبكات الافتراضية

| Department / VLAN | Router Sub-Interface | Network / Gateway IP | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- |
| **VLAN 10 (Students)** | `GigabitEthernet0/0/0.10` | `192.168.10.1` | `255.255.255.0` | `192.168.10.1` |
| **VLAN 20 (Faculty)** | `GigabitEthernet0/0/0.20` | `192.168.20.1` | `255.255.255.0` | `192.168.20.1` |
| **VLAN 30 (Admin)** | `GigabitEthernet0/0/0.30` | `192.168.30.1` | `255.255.255.0` | `192.168.30.1` |
| **HTTP / DNS Server** | `FastEthernet0 (NIC)` | `192.168.30.100` | `255.255.255.0` | `192.168.30.1` |

---

## Key Technical Highlights | أبرز الجوانب التقنية

- **OSI Layer-by-Layer PDU Flow Analysis:** Detailed packet trace of cross-subnet ICMP Echo (`Ping`) traffic from a Student PC (`192.168.10.2`) to the Admin Server (`192.168.30.100`), illustrating Layer 2 frame tagging/re-encapsulation and Layer 3 routing table lookups.
- **Structured OSI Troubleshooting Methodology:** Step-by-step diagnostic workflow covering Layer 1 (physical link verification), Layer 2 (VLAN port assignment & trunk pruning), and Layer 3 (default gateway & `dot1Q` sub-interface verification).

---

## Repository Contents | محتويات المستودع

```text
campus-network-packet-tracer/
├── campus_network.pkt           # Cisco Packet Tracer simulation file | ملف المحاكاة التفاعلي
├── Campus_Network_Report.pdf    # Technical report, IP scheme & OSI analysis | التقرير الفني وتحليل طبقات OSI
└── README.md                    # Bilingual documentation | ملف التوثيق باللغتين
