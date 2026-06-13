# 🐍 Python Network & Automation Scripts

Bu qovluqda şəbəkə inzibatçılığı, sistem idarəetməsi və avtomatlaşdırma üçün yazdığım və öyrəndiyim Python skriptlərini toplayıram.

---

## 🛠️ Skript 1: Sürətli Ping Yoxlayıcı (Network Ping Sweep)
Bu skript verilən IP ünvanının şəbəkədə aktiv (online) olub-olmadığını avtomatik yoxlayır.

```python
import os

def check_ping(ip):
    # Sistem komandası vasitəsilə ping göndərir
    response = os.system(f"ping -c 1 {ip}" if os.name != 'nt' else f"ping -n 1 {ip}")
    
    if response == 0:
        print(f"🟢 {ip} - Cihaz Aktivdir (Online)")
    else:
        print(f"🔴 {ip} - Cihaza Qoşulmaq Olmur (Offline)")

# Test etmək üçün
check_ping("8.8.8.8")
