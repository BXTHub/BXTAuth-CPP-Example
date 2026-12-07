<div align="center">

# 🔐 BXTAuth-CPP-Example

**Official BXT Auth v1.2 C++ Example + Pre-Built Ready-to-Use Library**  
Pre-configured for `https://bxthub.com/bxt-auth/api/1.2/` with built-in **Cloudflare DNS (1.1.1.1 / 1.0.0.1)** failover & automatic **HWID**.

[![BXT Auth](https://img.shields.io/badge/BXT%20Auth-v1.2-6366F1?style=for-the-badge)](https://bxthub.com/bxt-auth/)
[![DNS](https://img.shields.io/badge/Cloudflare%20DNS-1.1.1.1-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)](https://1.1.1.1)
[![License](https://img.shields.io/badge/License-MIT-10B981?style=for-the-badge)](./LICENSE)

[🌐 Dashboard](https://bxthub.com/bxt-auth/) · [🛠️ Library Source Project (BXTAuth-CPP-Lib)](https://github.com/BXTHub/BXTAuth-CPP-Lib) · [📚 All 17 Languages](https://github.com/BXTHub/BXT-Auth)

</div>

---

## 📦 Download / Clone

```bash
git clone https://github.com/BXTHub/BXTAuth-CPP-Example.git
cd BXTAuth-CPP-Example
```

Or click the green **<> Code → Download ZIP** button above.

## ⚡ Quick Run

1. Replace `your_app_name`, `your_owner_id`, and `your_app_secret` in the example file with your credentials from the [BXT Auth Dashboard](https://bxthub.com/bxt-auth/app/).
2. Run:

```bash
cl /EHsc /std:c++17 /MD /DCURL_STATICLIB /DSODIUM_STATIC /I"include\x64" example.cpp /link /LIBPATH:"x64" BXTAuth.lib libcurl.lib libsodium.lib ws2_32.lib crypt32.lib wldap32.lib normaliz.lib zlib.lib winhttp.lib advapi32.lib shell32.lib bcrypt.lib
```

## 🛠️ Need the Library Source Project?
See **[BXTAuth-CPP-Lib](https://github.com/BXTHub/BXTAuth-CPP-Lib)** to customize and rebuild the C++ library from source.