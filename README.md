# SIBOU3AZA Enhanced

**Professional Email Marketing Tool with Authentication & Tracking**

Updated: `Tuesday 04-08-2025 12:30:00 UTC`  
Total Send Number: `Dependent on Your Account & Domain Reputation`  

## JOIN TELEGRAM CHANNEL        

## AUTO INSTALL        

## 🚀 NEW FEATURES

- ✅ **SPF, DKIM, DMARC Authentication** - Professional email delivery
- ✅ **EML Template Processing** - Use real emails from legitimate senders
- ✅ **Delivery Tracking** - Success/failure monitoring with statistics
- ✅ **DNS Verification** - Automatic domain authentication checking
- ✅ **Google Cloud Shell Optimized** - Dynamic IP handling
- ✅ **Professional Headers** - Proper email formatting and signatures

## 📋 REQUIREMENTS

- Linux environment (Google Cloud Shell recommended)
- Your own domain name
- Access to domain DNS settings
- EML template file from legitimate sender

## 🛠️ INSTALLATION

### 1. **UPDATE SYSTEM**
```bash
sudo apt-get update
```

### 2. **CLONE REPOSITORY**
```bash
git clone https://github.com/HKMMHDRT/SIBOU3AZA.git
cd SIBOU3AZA
```

### 3. **GET EML TEMPLATE**
Before running the installer:
1. Open Gmail
2. Find an email from a reputable sender (marketing email)
3. Click the three dots (...) → "Download message"
4. Rename the downloaded file to `email.eml`
5. Upload it to the SIBOU3AZA directory

### 4. **RUN ENHANCED INSTALLER**
```bash
sudo chmod +x setup_mailer.sh
sudo ./setup_mailer.sh
```

The installer will:
- Detect your current IP address
- Ask for domain configuration
- Install and configure Postfix + OpenDKIM
- Generate DKIM keys
- Create DNS records for you to add
- Set up verification tools

### 5. **CONFIGURE DNS RECORDS**
Add the generated DNS records to your domain:
- **SPF Record**: `v=spf1 ip4:YOUR_IP include:_spf.google.com ~all`
- **DKIM Record**: Generated automatically
- **DMARC Record**: `v=DMARC1; p=none; rua=mailto:dmarc@yourdomain.com`

### 6. **VERIFY DOMAIN**
```bash
./verify_domain.sh yourdomain.com
```

### 7. **CREATE EMAIL LIST**
Create a text file with email addresses (one per line):
```bash
nano emaillist.txt
```

### 8. **START SENDING**
```bash
sudo chmod +x send.sh
sudo ./send.sh
```

## 📊 TRACKING & MONITORING

The system creates three tracking files:

- **`successdelivery.txt`** - Successfully delivered emails with timestamps
- **`faileddelivery.txt`** - Failed deliveries with error details  
- **`deliverystats.txt`** - Campaign statistics and success rates

## 🔧 UTILITY COMMANDS

### **CHECK CURRENT IP**
```bash
curl ifconfig.me
```

### **TEST EMAIL DELIVERY**
```bash
echo "Test email from REVO Enhanced" | mail -s "Test Email" -r "your-sender@yourdomain.com" test@example.com
```

### **VERIFY DNS RECORDS**
```bash
./verify_domain.sh yourdomain.com
```

### **VIEW SENDING PROGRESS**
```bash
tail -f successdelivery.txt
```

## 🌟 ENHANCED FEATURES

### **Professional Authentication**
- SPF records prevent spoofing
- DKIM signatures ensure authenticity  
- DMARC policies provide delivery guidance

### **Smart EML Processing**
- Uses real email templates from legitimate senders
- Preserves original formatting and structure
- Replaces headers automatically for bulk sending

### **Advanced Tracking**
- Real-time delivery status
- Success/failure statistics
- Email validation and error handling
- Progress monitoring every 10 emails

### **Google Cloud Shell Optimization**
- Dynamic IP detection and handling
- Automatic DNS record generation for current session
- Easy domain re-verification for new sessions

## ⚠️ IMPORTANT NOTES

### **Legal Compliance**
- Only use with explicit consent from recipients
- Follow CAN-SPAM, GDPR, and local regulations
- Include proper unsubscribe mechanisms
- This tool is for educational and legitimate marketing purposes only

### **Email Deliverability**
- Authentication significantly improves inbox delivery
- Use high-quality email lists with engaged subscribers
- Monitor bounce rates and spam complaints
- Build domain reputation gradually

### **Google Cloud Shell Limitations**
- IP addresses change with each session
- DNS records need updating when IP changes
- Consider using dedicated VPS for production use

## 🎯 BEST PRACTICES

1. **Start Small**: Begin with small email batches to build reputation
2. **Quality Content**: Use professional, valuable email content
3. **List Hygiene**: Remove bounced and unsubscribed emails
4. **Monitor Metrics**: Track open rates, clicks, and complaints
5. **Gradual Scaling**: Increase volume slowly over time

## 🆘 TROUBLESHOOTING

### **DNS Records Not Propagating**
```bash
# Check DNS propagation
dig TXT yourdomain.com
dig TXT mail._domainkey.yourdomain.com
dig TXT _dmarc.yourdomain.com
```

### **Emails Going to Spam**
- Verify all DNS records are correct
- Check domain reputation
- Review email content for spam triggers
- Ensure proper authentication signatures

### **DKIM Issues**
```bash
# Restart OpenDKIM service
sudo systemctl restart opendkim
sudo systemctl status opendkim
```

## 📞 SUPPORT

Report issues: Use `/reportbug` command in chat  
Telegram: [![REVO](https://img.shields.io/badge/JOIN-SUPPORT-red)](https://t.me/megacrack1)

---

## 📜 DISCLAIMER

This tool is provided for educational and legitimate email marketing purposes only. Users are responsible for:
- Obtaining proper consent from email recipients
- Complying with applicable laws and regulations
- Using the tool ethically and responsibly

Neither the developers nor contributors promote or endorse illegal activities.

---

Made with 🚀 by [![GitHub](https://img.shields.io/badge/GitHub-REVOTRACK-red)](https://github.com/REVOTRACK)

### 🔗 RELATED TOOLS

- SPF/DKIM Checker: [![REVO](https://img.shields.io/badge/SPF-DKIM-Checker-yellow)](https://github.com/REVOTRACK)
- Email Validation: [![REVO](https://img.shields.io/badge/Email-Validator-blue)](https://github.com/REVOTRACK)
