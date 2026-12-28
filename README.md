# SDR
[Software-Defined Radio](https://en.wikipedia.org/wiki/Software-defined_radio)

## Electromagnetic Spectrum
![image](https://github.com/shehio/SDR/assets/4094464/d0c16fe7-4715-4467-8d09-47189fbae50c)
Source: [Wikimedia](https://en.wikipedia.org/wiki/Electromagnetic_spectrum).

## Applications

### Metro Systems
| Location | Card Name | Protocol |
|---|---|---|
| Boston | Charlie (original card) | MIFARE Classic |
| London | Oyster | MIFARE Classic / MIFARE DESFire EV1 |
| NYC | OMNY | Contactless EMV |
| Paris | Navigo Easy | [Calypso](https://en.wikipedia.org/wiki/Calypso_(electronic_ticketing_system)) |
| Seattle | Orca | MIFARE DESFire EV1 |


## Standards
### Radio Frequency ID (RFID)
RFID cards have a microchip and an antenna to communicate with the readers. They follow different protocols that allow or do not allow encryption and handshake.

#### Standard Proximity Cards [125 kHz]
Outdated cards that don't have any encryption.

#### Contactless Smart Cards [13.56 MHz]
They have a smaller read distance, and their security depends on the card. In the [MIFARE](https://en.wikipedia.org/wiki/MIFARE) family, Classic cards use the broken Crypto-1 cipher, while DESFire EV1 and EV2 support AES 128 encryption (and the older DES and 3DES). NFC (Near Field Communication) uses the same frequency.


---
### How Does MIFARE DESFire EV1 Work?
1. The reader initiates the conversation by creating an RF field, which powers the card's chip and allows data transmission.
2. Mutual Three-Pass Authentication using a security handshake.
3. Application-level authentication.
4. File Access and Operations include reading data, writing data, incrementing or decrementing values, and creating or deleting files.

```c
// Credit Application using libfreefare API
// Assumes a connected tag. Each call returns a negative value on failure, so check it in real code.

#define KEY_NO 1 // a key that is allowed to credit the file
#define FILENO 1
#define CREDIT_AMOUNT 2

mifare_desfire_select_application(tag, app_id);
mifare_desfire_authenticate(tag, KEY_NO, key);

mifare_desfire_credit (tag, FILENO, CREDIT_AMOUNT);
mifare_desfire_commit_transaction(tag);

int32_t balance;

mifare_desfire_get_value(tag, FILENO, &balance);
printf("Balance is now %d\n", balance);
```
Code from [Rory Flynn](https://youtu.be/ZSrOq40z1i8?si=PevuQKsnRwp0PTmi) using [libfreefare](https://github.com/nfc-tools/libfreefare).
