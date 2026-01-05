# 📱 Android SOAP Banking App

Application Android native en **Kotlin** pour gérer des comptes bancaires via un service web **SOAP** (Spring Boot + Apache CXF).

## 📸 Screenshots

![alt text](image-2.png)
![alt text](image-1.png)

## ✨ Fonctionnalités

- 📋 **Consultation** des comptes bancaires
- ➕ **Création** de nouveaux comptes (Courant/Épargne)
- 🗑️ **Suppression** de comptes
- 🔄 Communication **SOAP** avec parsing XML
- ⚡ Interface réactive avec `RecyclerView` et `Coroutines`

## 🛠️ Stack Technique

- **Kotlin** + Material Design
- **ksoap2-android** pour le protocole SOAP
- **Coroutines** (Dispatchers.IO)
- Backend: **Spring Boot + Apache CXF**

## 📂 Structure

```
ma.projet.soapclient
├── adapter/CompteAdapter.kt    # RecyclerView
├── beans/                      # Modèles (Compte, TypeCompte)
├── ws/Service.kt               # Logique SOAP
└── MainActivity.kt             # UI principale
```

## ⚙️ Configuration

### `ws/Service.kt`

```kotlin
NAMESPACE = "http://ws.demo.example.org/"  // Doit correspondre au WSDL
URL = "http://10.0.2.2:8080/services/ws"   // Émulateur
// URL = "http://192.168.x.x:8080/services/ws"  // Téléphone physique
```

### `AndroidManifest.xml`

```xml
<uses-permission android:name="android.permission.INTERNET" />
<application android:usesCleartextTraffic="true">
```

## 🚀 Installation

```bash
# 1. Cloner le projet
git clone https://github.com/anouar-bm/TP-14-Client-Soap-Android-Kotlin-avec-KSOAP.git

# 2. Ouvrir dans Android Studio et synchroniser Gradle

# 3. Configurer l'URL dans Service.kt

# 4. Lancer le backend SOAP (http://localhost:8080/services/ws?wsdl)

# 5. Run ▶️
```

## 🐛 Troubleshooting

| Erreur                                 | Solution                                        |
| -------------------------------------- | ----------------------------------------------- |
| `SocketTimeout` / `Connection Refused` | Vérifier réseau WiFi et pare-feu (port 8080)    |
| `Unexpected wrapper element`           | Vérifier `NAMESPACE` identique au serveur       |
| Crash au lancement                     | Vérifier permission `INTERNET` dans le manifest |
