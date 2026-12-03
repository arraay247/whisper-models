whisper.cpp model ggml-large-v3-turbo-q5_0 split into parts. SHA1 e050f7970618a659205450ad97eb95a18d69c9ee. License MIT (OpenAI Whisper).

## Reassemble

Windows:

```
copy /b model.part00+model.part01+model.part02+model.part03+model.part04+model.part05+model.part06 ggml-large-v3-turbo-q5_0.bin
```

Linux/Mac:

```
cat model.part0* > ggml-large-v3-turbo-q5_0.bin
```

SHA1: e050f7970618a659205450ad97eb95a18d69c9ee
