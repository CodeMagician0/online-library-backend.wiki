Password in the configuration file is encrypted by [jayspt](https://github.com/ulisesbocchio/jasypt-spring-boot)

To encrypt your password, make sure the current path is the same with **pom.xml** then Run:
```sh
mvn jasypt:encrypt-value -Djasypt.encryptor.password=KEY -Djasypt.plugin.value=PWD
# KEY is the secret key used for encryption and decryption
# PWD is the content that is being encrypted
```
To decrypt your password, Run
```sh
mvn jasypt:decrypt-value -Djasypt.encryptor.password=KEY -Djasypt.plugin.value=ENC_PWD
# KEY is the secret key used for encryption and decryption
# ENC_PWD is the content that is being decrypted
```