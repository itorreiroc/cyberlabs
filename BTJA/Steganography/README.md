# BTJA - Steganography Activity and Quiz
---

### 1. Embed the file 'secretmessage.txt' inside the cover file 'coverfile.jpg' and name the output stegofile 'hiddenmessage.jpg'. What is the full command you would use to do this?

```bash
steghide embed -ef secretmessage.txt -cf coverfile.jpg -sf hiddenmessage.jpg
```

- embed : adjuntar datos embebidos
- -ef : Elige archivo para adjuntar
- -cf : Elige archivo de portada
- -sf : Elige archivo destino


### 2. Flag 1 is hidden inside a text file in one of the steganography files. What is the value?

First, we need to check all files in the directory using `file` command:

```bash
file *.*
```

![command file check](images/file.png)

Now that we have confirmed that the .mp3 and .wav files are audio files, we can look for flags inside the image files using the `steghide` tool:

```bash
steghide extract -sf pizza.jpg    
Anotar salvoconducto: 
anot� los datos extra�dos e/"FLAG1.txt".
```

![Flag1](images/steghide-flag1.png)

### 3. Flag 2 is hidden inside a text file in one of the steganography files. What is the value?

Same as question 2.

![Flag2](images/steghide-flag2.png)

### 4. Flag 3 is hidden inside a text file in one of the steganography files. What is the value?

Same as questions 2 and 3.

![Flag3](images/steghide-flag3.png)





