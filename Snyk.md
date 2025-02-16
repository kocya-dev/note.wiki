### note

* [Supported languages, package managers, and frameworks](https://docs.snyk.io/supported-languages-package-managers-and-frameworks)

### GitHub Actions

```ts
    steps:
      - uses: actions/checkout@v4
      - name: snyk actions
        continue-on-error: true
        uses: snyk/actions/node@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
        with:
          args: --sarif-file-output=snyk.sarif --dev
      - name: Upload result to GitHub Code Scanning
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: snyk.sarif
      - name: snyk actions code
        continue-on-error: true
        uses: snyk/actions/node@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
        with:
          command: code test
          args: --sarif-file-output=snyk-code.sarif
      - name: Upload result to GitHub Code Scanning
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: snyk-code.sarif
```

上記でsarifファイルをuploadするとCodeQLの表示箇所にtest=snyk open source, code test=snyk code として表示される

![image](https://github.com/user-attachments/assets/1447aa6e-17f9-4e2e-a4a8-4b34602856d5)

### Settings

PRのstatus check追加

![image](https://github.com/user-attachments/assets/8e18626c-3aaf-496c-b9d4-6541cc98af18)
