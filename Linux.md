# دستورات عمومی سرور:

## اتصال سرور لینوکسی به شکن:
```bash
sudo nano /etc/systemd/resolved.conf
```
```bash
[Resolve]
DNS=178.22.122.101 185.51.200.1
Domains=~.
```
```bash
sudo systemctl restart systemd-resolved
```
---
## مشاهده میزان ریسورس سرور:
```bash
awk -v cores="$(nproc)" '/MemTotal/{t=$2}/MemAvailable/{a=$2}END{
  printf "CPU  | کل: %-2d هسته      | مصرف: %-6s (%.1f%%) | آزاد: %-6s (%.1f%%)\n", cores, cpu_u"%", 100-cpu_i, cpu_i"%", cpu_i
  printf "RAM  | کل: %-5.2f GB     | مصرف: %-5.2f GB (%.1f%%) | آزاد: %-5.2f GB (%.1f%%)\n", t/1024/1024, (t-a)/1024/1024, ((t-a)/t)*100, a/1024/1024, (a/t)*100
}' cpu_u="$(top -bn1 | grep 'Cpu(s)' | awk '{print 100-$8}')" \
   cpu_i="$(top -bn1 | grep 'Cpu(s)' | awk '{print $8}')" /proc/meminfo && \
df -h / | awk 'NR==2{printf "Disk | کل: %-7s     | مصرف: %-7s (%s) | آزاد: %-7s (%s) (روت /)\n", $2, $3, $5, $4, 100-int($5)"%"}'
```
---
## دانلود پکیج‌های نوگت
### روش اول:
```bash
set -e

# Format: "package_name:version"
packages=(
  "microsoft.aspnetcore.authentication.jwtbearer:10.0.11"
  "microsoft.aspnetcore.openapi:10.0.11"
  "microsoft.entityframeworkcore.sqlserver:10.0.11"
  "microsoft.entityframeworkcore.tools:10.0.11"
  "microsoft.entityframeworkcore.design:10.0.11"
  "swashbuckle.aspnetcore:10.2.3"
  "microsoft.data.sqlclient:6.1.6"
  "system.configuration.configurationmanager:9.0.13"
  "system.security.cryptography.pkcs:9.0.13"
)

for item in "${packages[@]}"; do
  pkg="${item%%:*}"
  ver="${item##*:}"
  echo "Downloading $pkg ($ver)..."
  curl -fSL -o "${pkg}.${ver}.nupkg" "https://www.nuget.org/api/v2/package/${pkg}/${ver}"
done

echo "All packages downloaded successfully!"
```
### روش دوم:
```bash
curl -fSL -o microsoft.data.sqlclient.extensions.abstractions.7.0.1.nupkg "https://www.nuget.org/api/v2/package/Microsoft.Data.SqlClient.Extensions.Abstractions/7.0.1"
```
---
## پوش کردن پکیج‌های نوگت در نکسوز:
* ایجاد فایل زیر در مسیر پکیج‌ها:
```bash
mkdir ./nugetpackage
```
```bash
vim Nuget.config
```
```bash
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <add key="PDNNuget"
         value="http://192.168.57.50:8081/repository/nuget-group/index.json"
         allowInsecureConnections="true" />

    <add key="PDNNugetPush"
         value="http://192.168.57.50:8081/repository/nuget-hosted/"
         allowInsecureConnections="true" />
  </packageSources>
</configuration>
```
* و مرحله بعد پوش کردن در نکسوز:
```bash
dotnet nuget push "*.nupkg" -k a0e46a9c-7a15-32ac-83c4-4005d39b60d5 -s http://192.168.57.50:8081/repository/nuget-hosted/ --skip-duplicate --configfile Nuget.config
```
## اتصال سرور لینوکسی به نکسوز
```bash
sud o vim /etc/apt/sources.list 
```
`deb (Nexusaddress:port(192.168.57.50:8081))/repository/ubuntu-proxy/ jammy main universe restricted multiverse
deb http://192.168.57.50:8081/repository/ubuntu-proxy/ jammy-updates main universe restricted multiverse
deb-src http://192.168.57.50:8081/repository/ubuntu-proxy/ jammy main universe restricted multiverse
deb http://192.168.57.50:8081/repository/ubuntu-security-proxy/ jammy main universe restricted multiverse
deb http://192.168.57.50:8081/repository/ubuntu-security-proxy/ jammy-updates main universe restricted multiverse
deb-src http://192.168.57.50:8081/repository/ubuntu-security-proxy/ jammy main universe restricted multiverse
deb [trusted=yes] http://192.168.57.50:8081/repository/docker-apt-proxy-ubuntu/ jammy stable
`
- نکته:‌ این برای توزیع ubuntu لینوکس و jammy می‌باشد درصورتی که توزیع متفاوت اسن باید تغییر کند.
- `ضمناً برای درست استفاده شدن این سورس لیست باید یک certificate به نام rootCA.crt اضافه کنیم به سرور و در مسیر /usr/local/share/ca-certificates میریزیم و بعد از آن دستور sudo update-ca-certificates رو میزنیم `

---
