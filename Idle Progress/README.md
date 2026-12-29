If you manually open .txt file you might see unreadable text. It's OK because it is encrypted.
`idle-progress-data.txt` file contains **XOR-encrypted JSON**.

- Text encoding — UTF-8.
- XOR pass— `my-secret`.
- Output is fully readable JSON file.

That's why we see all the sqaure rubbish 

Encryption and second coding is executed with single XOR-operation. That's the way game works.

**Do not save encrypted JSON over the original savefile (the one you already have)** — game only supports ciphered ones.
By the way XOR-key is located in `Assembly-CSharp.dll` in Steam game directory.

While analysing `PlayerPrefsManager.Awake()` method there is a line that says `EncryptionSecret = "my-secret"`.

Then i checked  `FBPP.DataScrambler()`. It appies XOR to every character in JSON repeating the key over and over.
