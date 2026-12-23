# 0/1 Knapsack


### Questions

<details>
<summary>Identification of this Pattern</summary>
- Pattern covers problems where you include/exclude an item to find an optimal solution (min/max)
- Unbounded knapsack - supply of items is unlimited
- Fractional Knapsack is Greedy - _**Link to that**_

</details>

<details>
<summary>[0/1 Knapsack Problem](https://www.geeksforgeeks.org/problems/0-1-knapsack-problem0945/1) - Given list of items with their values and weights and a bag with weight W, choose items to fill in the bag such that profit is maximised.</summary>
- We need **BASE CONDITION + CHOICE DIAGRAM**

![New_Note.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fc30da06-f738-4c2c-a16f-77a084f018eb/New_Note.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665QYWDNHQ%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T153030Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEH4aCXVzLXdlc3QtMiJGMEQCIEpgz3jh4mEy87XdkoYMA9eWfGBXrOUC69pqqCDv4i9yAiAj8SPBAkkMGh4l5Jg2XuQs%2B86iwVUoCIqfwoEV5u9yMyqOBAhHEAAaDDYzNzQyMzE4MzgwNSIMGIQ8od0RfIKmCIrIKusD1qjVl3BwpI1EL2v9lAe8R5%2FOdmZpNdxQzhj0kEZk3IEyUbxxCI9SlB6FGGBik8BbAN5TfYbbJ9rPJB19Gp4atWdxKf%2FTH%2FjU5fqc%2FmqQ9uwx1WsQfrNeUvlj02sNkZiBR5mELyTyjWdLoK669oOZ3WUwvugtz65f1%2FZ8MDtrhZ1onhX6fjVtgt1oBqO3DpGVL7z26MrNxsAUGqVVuXTPzkbjBrRS3iKBy3aj%2Bghe%2BDH2oL1zgZ8w9WLTieTa%2Fhm6jXUNbm52qJ9zUa2%2BCl6bbynd817nH0r2Ub2p%2Fj1SCx1Mf0WDCTbWQ6XtfKUIGDIzqr76m6qUJXEpBU9DyTx5rABvhJtzvxfHgpiVli0lFTE7%2BR9TW%2FdjzCFPn4XX3syZS7v4q5Imv%2BWn9PNYxNpEc%2FGmQauJ9Z92TAVch7DTuqivlX5h0TPHIsBlhYq7Su%2BkEhuK5uKnVrNm9pvnCiYmWRMKHoUpzqpnauWjtlgCgEUMAZPIfyy2ID5b8VVZ1mno52i90%2FSHTRAALSRGIl%2F3Z0Gq0nwX53Xalg5ZHsXNqH7A9xlEzsC8wGliRgMFCz3sX2b0Z91KRgXFpAgZga8fbuhgDGIW1sj9YI2Vb7DZN21w3tDPdBnIvoN50JQCQLgFA4n186rti8SsyX8wnaqv2QY6lwETSbmBa8MI9VEJvVd2i%2BnlndNQCmjGeYGi9vmkE2RpEThyLxOjD3e%2Fn0br%2BF2%2FMqLN6QcvgIirZkgnAcJI2slo4Zt9XQJxnZpCwnjkeoKWZVM%2BJH3zZsk4B%2Fp6ewm8FSFQ%2B1h2z0RrD8BQMFDsxD6A%2FaiRaZvCE1WbeyKgrG0OuRkCcnv3iRxcuPMSLXlX8J63lz8bslhy&X-Amz-Signature=b146599c702cc2d4c9efef2681481af7012fdf65800aa31d8581743f827106f6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=3a09f1836e41407e&x-notion-source=api)


![IMG_5016.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/10332961-23e6-45c8-ac92-2ca0f365732b/IMG_5016.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665QYWDNHQ%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T153030Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEH4aCXVzLXdlc3QtMiJGMEQCIEpgz3jh4mEy87XdkoYMA9eWfGBXrOUC69pqqCDv4i9yAiAj8SPBAkkMGh4l5Jg2XuQs%2B86iwVUoCIqfwoEV5u9yMyqOBAhHEAAaDDYzNzQyMzE4MzgwNSIMGIQ8od0RfIKmCIrIKusD1qjVl3BwpI1EL2v9lAe8R5%2FOdmZpNdxQzhj0kEZk3IEyUbxxCI9SlB6FGGBik8BbAN5TfYbbJ9rPJB19Gp4atWdxKf%2FTH%2FjU5fqc%2FmqQ9uwx1WsQfrNeUvlj02sNkZiBR5mELyTyjWdLoK669oOZ3WUwvugtz65f1%2FZ8MDtrhZ1onhX6fjVtgt1oBqO3DpGVL7z26MrNxsAUGqVVuXTPzkbjBrRS3iKBy3aj%2Bghe%2BDH2oL1zgZ8w9WLTieTa%2Fhm6jXUNbm52qJ9zUa2%2BCl6bbynd817nH0r2Ub2p%2Fj1SCx1Mf0WDCTbWQ6XtfKUIGDIzqr76m6qUJXEpBU9DyTx5rABvhJtzvxfHgpiVli0lFTE7%2BR9TW%2FdjzCFPn4XX3syZS7v4q5Imv%2BWn9PNYxNpEc%2FGmQauJ9Z92TAVch7DTuqivlX5h0TPHIsBlhYq7Su%2BkEhuK5uKnVrNm9pvnCiYmWRMKHoUpzqpnauWjtlgCgEUMAZPIfyy2ID5b8VVZ1mno52i90%2FSHTRAALSRGIl%2F3Z0Gq0nwX53Xalg5ZHsXNqH7A9xlEzsC8wGliRgMFCz3sX2b0Z91KRgXFpAgZga8fbuhgDGIW1sj9YI2Vb7DZN21w3tDPdBnIvoN50JQCQLgFA4n186rti8SsyX8wnaqv2QY6lwETSbmBa8MI9VEJvVd2i%2BnlndNQCmjGeYGi9vmkE2RpEThyLxOjD3e%2Fn0br%2BF2%2FMqLN6QcvgIirZkgnAcJI2slo4Zt9XQJxnZpCwnjkeoKWZVM%2BJH3zZsk4B%2Fp6ewm8FSFQ%2B1h2z0RrD8BQMFDsxD6A%2FaiRaZvCE1WbeyKgrG0OuRkCcnv3iRxcuPMSLXlX8J63lz8bslhy&X-Amz-Signature=dbf2cd175761f0f9dbca0ff075ca2588bb7bc633538dc817cd4d4d3bb0258401&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=df75f2ab74f7033d&x-notion-source=api)


![IMG_5018.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/71d60d4b-b1fd-4980-ad3c-eb689eca2606/IMG_5018.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665QYWDNHQ%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T153030Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEH4aCXVzLXdlc3QtMiJGMEQCIEpgz3jh4mEy87XdkoYMA9eWfGBXrOUC69pqqCDv4i9yAiAj8SPBAkkMGh4l5Jg2XuQs%2B86iwVUoCIqfwoEV5u9yMyqOBAhHEAAaDDYzNzQyMzE4MzgwNSIMGIQ8od0RfIKmCIrIKusD1qjVl3BwpI1EL2v9lAe8R5%2FOdmZpNdxQzhj0kEZk3IEyUbxxCI9SlB6FGGBik8BbAN5TfYbbJ9rPJB19Gp4atWdxKf%2FTH%2FjU5fqc%2FmqQ9uwx1WsQfrNeUvlj02sNkZiBR5mELyTyjWdLoK669oOZ3WUwvugtz65f1%2FZ8MDtrhZ1onhX6fjVtgt1oBqO3DpGVL7z26MrNxsAUGqVVuXTPzkbjBrRS3iKBy3aj%2Bghe%2BDH2oL1zgZ8w9WLTieTa%2Fhm6jXUNbm52qJ9zUa2%2BCl6bbynd817nH0r2Ub2p%2Fj1SCx1Mf0WDCTbWQ6XtfKUIGDIzqr76m6qUJXEpBU9DyTx5rABvhJtzvxfHgpiVli0lFTE7%2BR9TW%2FdjzCFPn4XX3syZS7v4q5Imv%2BWn9PNYxNpEc%2FGmQauJ9Z92TAVch7DTuqivlX5h0TPHIsBlhYq7Su%2BkEhuK5uKnVrNm9pvnCiYmWRMKHoUpzqpnauWjtlgCgEUMAZPIfyy2ID5b8VVZ1mno52i90%2FSHTRAALSRGIl%2F3Z0Gq0nwX53Xalg5ZHsXNqH7A9xlEzsC8wGliRgMFCz3sX2b0Z91KRgXFpAgZga8fbuhgDGIW1sj9YI2Vb7DZN21w3tDPdBnIvoN50JQCQLgFA4n186rti8SsyX8wnaqv2QY6lwETSbmBa8MI9VEJvVd2i%2BnlndNQCmjGeYGi9vmkE2RpEThyLxOjD3e%2Fn0br%2BF2%2FMqLN6QcvgIirZkgnAcJI2slo4Zt9XQJxnZpCwnjkeoKWZVM%2BJH3zZsk4B%2Fp6ewm8FSFQ%2B1h2z0RrD8BQMFDsxD6A%2FaiRaZvCE1WbeyKgrG0OuRkCcnv3iRxcuPMSLXlX8J63lz8bslhy&X-Amz-Signature=46d7d430e768f478efca8f14cd0f83a2c3a06d48e7d3d696c1161f6f3d03cf3b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=7ecd238a3914631b&x-notion-source=api)


![e0b602d1-e284-4d12-9f97-9c0da6b269fd.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/04534d47-52bd-41da-b25a-3ee7ec40f969/e0b602d1-e284-4d12-9f97-9c0da6b269fd.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466S3YYSVXR%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T153030Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEH4aCXVzLXdlc3QtMiJHMEUCIQCNgcCaA9d8LfiwGtU2VYWCnwmJGFM7hZmbxr7%2BoHPXYAIgbVwV%2FmfnIhNyZ3G4HAzLJv5zokjaMVgx1jysdo0mw3oqjgQIRxAAGgw2Mzc0MjMxODM4MDUiDLSnRX8Lg5Gt6feZuirrA1%2FilKe3qOY3RLJcp%2BqOIYaBgHvkgpvmTqEkbjXx%2BaRbXeHoUaEr%2FrDDk4svjYW7XYEibVRNIz%2B1viv3qHnWd7qG5IywVNvwiv8yuXS4bEAgx4uQtoHwoAhL9shb3F2ih0uXQ8lbFzGtragHiZA77ld4VCGLsZmfdPzUrrBNCiX88S4MULvLgyM2a8lZNJEihHDcPjzUJjrgDs5hN6hR2e%2Btu%2FCgfYz2yail5E%2FvLy0Dv4sKxDikrBtTJHyopEfsrKGvBMoCaoHTvKEomlSDzu6nTheitzsHPejahn%2Bki2WAYQRPT1D5HDAFljJ7eJAZ6bwxXuO4UOww%2FBTTJA%2FzsRsibgwxcjlpHpHGqdDCAwbYfQ3pcD0CzjSt4SbJvMgWcrBKDIvjAJUEBcy5v0%2BAz%2BkLkBIOHHoMctNaSKG8cT2Xnczv7oveUbXjlUmehYsnmHnlBQplYH2pT%2FI5c8ifoQ50TPzA2IgzxCUZgstz%2FkeN59%2BD9hoWmREhtc70tmyu1yKFkskdW%2Fq%2FAUdIm0mBIbo06u7AJOKtlOgptiFMlANPGVwx7xLYeeGhwCmNkn8fO7hhy2c7FF1b5s9%2BlaAGTqOp5n055WFBB3w8SbQMaOwuyR2x%2F9G8vuNeaN2iXIaYxw5jcNwOqFLMEOufMPypr9kGOpYB5kDR%2BV9vSaLrycfhZ%2BJ1K7TKw79A6D%2BeRb5AWWA%2FfikwPd6ai74ffZa6UnKqpKbYAR3nYf8J%2BpGt%2FCgKeBZd94PpNUajtSomeCwjPVbqwxtcrDuH2omoIUaQoMzIH%2FXJeovGHvaNYR6mgve0JG4yAkNx%2FKE9XN4%2BNBaAlLy0Cx%2Fh6y2lp3AQeGbMZwA%2BeTjNH51AGFPU&X-Amz-Signature=ab7a33f3b63d3e22569112a3806ad984bcc1f3c4adbb6323c02379434cbd0961&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=6a51e95bca266c62&x-notion-source=api)


![IMG_5017.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/d394bc01-d8d5-4fb8-9a76-ab7046fd24f6/IMG_5017.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466S3YYSVXR%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T153030Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEH4aCXVzLXdlc3QtMiJHMEUCIQCNgcCaA9d8LfiwGtU2VYWCnwmJGFM7hZmbxr7%2BoHPXYAIgbVwV%2FmfnIhNyZ3G4HAzLJv5zokjaMVgx1jysdo0mw3oqjgQIRxAAGgw2Mzc0MjMxODM4MDUiDLSnRX8Lg5Gt6feZuirrA1%2FilKe3qOY3RLJcp%2BqOIYaBgHvkgpvmTqEkbjXx%2BaRbXeHoUaEr%2FrDDk4svjYW7XYEibVRNIz%2B1viv3qHnWd7qG5IywVNvwiv8yuXS4bEAgx4uQtoHwoAhL9shb3F2ih0uXQ8lbFzGtragHiZA77ld4VCGLsZmfdPzUrrBNCiX88S4MULvLgyM2a8lZNJEihHDcPjzUJjrgDs5hN6hR2e%2Btu%2FCgfYz2yail5E%2FvLy0Dv4sKxDikrBtTJHyopEfsrKGvBMoCaoHTvKEomlSDzu6nTheitzsHPejahn%2Bki2WAYQRPT1D5HDAFljJ7eJAZ6bwxXuO4UOww%2FBTTJA%2FzsRsibgwxcjlpHpHGqdDCAwbYfQ3pcD0CzjSt4SbJvMgWcrBKDIvjAJUEBcy5v0%2BAz%2BkLkBIOHHoMctNaSKG8cT2Xnczv7oveUbXjlUmehYsnmHnlBQplYH2pT%2FI5c8ifoQ50TPzA2IgzxCUZgstz%2FkeN59%2BD9hoWmREhtc70tmyu1yKFkskdW%2Fq%2FAUdIm0mBIbo06u7AJOKtlOgptiFMlANPGVwx7xLYeeGhwCmNkn8fO7hhy2c7FF1b5s9%2BlaAGTqOp5n055WFBB3w8SbQMaOwuyR2x%2F9G8vuNeaN2iXIaYxw5jcNwOqFLMEOufMPypr9kGOpYB5kDR%2BV9vSaLrycfhZ%2BJ1K7TKw79A6D%2BeRb5AWWA%2FfikwPd6ai74ffZa6UnKqpKbYAR3nYf8J%2BpGt%2FCgKeBZd94PpNUajtSomeCwjPVbqwxtcrDuH2omoIUaQoMzIH%2FXJeovGHvaNYR6mgve0JG4yAkNx%2FKE9XN4%2BNBaAlLy0Cx%2Fh6y2lp3AQeGbMZwA%2BeTjNH51AGFPU&X-Amz-Signature=0a3d33032896f8809f9d8ed247d989ea50c53d1c681f1389c7f0ac2d7e0a7566&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4016d267b92edb38&x-notion-source=api)


![IMG_5019.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fbaaf07e-b836-4861-b202-a74ed548abb8/IMG_5019.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466S3YYSVXR%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T153030Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEH4aCXVzLXdlc3QtMiJHMEUCIQCNgcCaA9d8LfiwGtU2VYWCnwmJGFM7hZmbxr7%2BoHPXYAIgbVwV%2FmfnIhNyZ3G4HAzLJv5zokjaMVgx1jysdo0mw3oqjgQIRxAAGgw2Mzc0MjMxODM4MDUiDLSnRX8Lg5Gt6feZuirrA1%2FilKe3qOY3RLJcp%2BqOIYaBgHvkgpvmTqEkbjXx%2BaRbXeHoUaEr%2FrDDk4svjYW7XYEibVRNIz%2B1viv3qHnWd7qG5IywVNvwiv8yuXS4bEAgx4uQtoHwoAhL9shb3F2ih0uXQ8lbFzGtragHiZA77ld4VCGLsZmfdPzUrrBNCiX88S4MULvLgyM2a8lZNJEihHDcPjzUJjrgDs5hN6hR2e%2Btu%2FCgfYz2yail5E%2FvLy0Dv4sKxDikrBtTJHyopEfsrKGvBMoCaoHTvKEomlSDzu6nTheitzsHPejahn%2Bki2WAYQRPT1D5HDAFljJ7eJAZ6bwxXuO4UOww%2FBTTJA%2FzsRsibgwxcjlpHpHGqdDCAwbYfQ3pcD0CzjSt4SbJvMgWcrBKDIvjAJUEBcy5v0%2BAz%2BkLkBIOHHoMctNaSKG8cT2Xnczv7oveUbXjlUmehYsnmHnlBQplYH2pT%2FI5c8ifoQ50TPzA2IgzxCUZgstz%2FkeN59%2BD9hoWmREhtc70tmyu1yKFkskdW%2Fq%2FAUdIm0mBIbo06u7AJOKtlOgptiFMlANPGVwx7xLYeeGhwCmNkn8fO7hhy2c7FF1b5s9%2BlaAGTqOp5n055WFBB3w8SbQMaOwuyR2x%2F9G8vuNeaN2iXIaYxw5jcNwOqFLMEOufMPypr9kGOpYB5kDR%2BV9vSaLrycfhZ%2BJ1K7TKw79A6D%2BeRb5AWWA%2FfikwPd6ai74ffZa6UnKqpKbYAR3nYf8J%2BpGt%2FCgKeBZd94PpNUajtSomeCwjPVbqwxtcrDuH2omoIUaQoMzIH%2FXJeovGHvaNYR6mgve0JG4yAkNx%2FKE9XN4%2BNBaAlLy0Cx%2Fh6y2lp3AQeGbMZwA%2BeTjNH51AGFPU&X-Amz-Signature=ddaa5994f39a02b5bccc9c97e0fbc550394944289fbba1376fbe56f3b7274635&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=fd10946d9877c6c4&x-notion-source=api)


![43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/800820a1-f0c0-432c-bc83-8a0f01a31eb4/43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466S3YYSVXR%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T153030Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEH4aCXVzLXdlc3QtMiJHMEUCIQCNgcCaA9d8LfiwGtU2VYWCnwmJGFM7hZmbxr7%2BoHPXYAIgbVwV%2FmfnIhNyZ3G4HAzLJv5zokjaMVgx1jysdo0mw3oqjgQIRxAAGgw2Mzc0MjMxODM4MDUiDLSnRX8Lg5Gt6feZuirrA1%2FilKe3qOY3RLJcp%2BqOIYaBgHvkgpvmTqEkbjXx%2BaRbXeHoUaEr%2FrDDk4svjYW7XYEibVRNIz%2B1viv3qHnWd7qG5IywVNvwiv8yuXS4bEAgx4uQtoHwoAhL9shb3F2ih0uXQ8lbFzGtragHiZA77ld4VCGLsZmfdPzUrrBNCiX88S4MULvLgyM2a8lZNJEihHDcPjzUJjrgDs5hN6hR2e%2Btu%2FCgfYz2yail5E%2FvLy0Dv4sKxDikrBtTJHyopEfsrKGvBMoCaoHTvKEomlSDzu6nTheitzsHPejahn%2Bki2WAYQRPT1D5HDAFljJ7eJAZ6bwxXuO4UOww%2FBTTJA%2FzsRsibgwxcjlpHpHGqdDCAwbYfQ3pcD0CzjSt4SbJvMgWcrBKDIvjAJUEBcy5v0%2BAz%2BkLkBIOHHoMctNaSKG8cT2Xnczv7oveUbXjlUmehYsnmHnlBQplYH2pT%2FI5c8ifoQ50TPzA2IgzxCUZgstz%2FkeN59%2BD9hoWmREhtc70tmyu1yKFkskdW%2Fq%2FAUdIm0mBIbo06u7AJOKtlOgptiFMlANPGVwx7xLYeeGhwCmNkn8fO7hhy2c7FF1b5s9%2BlaAGTqOp5n055WFBB3w8SbQMaOwuyR2x%2F9G8vuNeaN2iXIaYxw5jcNwOqFLMEOufMPypr9kGOpYB5kDR%2BV9vSaLrycfhZ%2BJ1K7TKw79A6D%2BeRb5AWWA%2FfikwPd6ai74ffZa6UnKqpKbYAR3nYf8J%2BpGt%2FCgKeBZd94PpNUajtSomeCwjPVbqwxtcrDuH2omoIUaQoMzIH%2FXJeovGHvaNYR6mgve0JG4yAkNx%2FKE9XN4%2BNBaAlLy0Cx%2Fh6y2lp3AQeGbMZwA%2BeTjNH51AGFPU&X-Amz-Signature=f21f929d18032c827286aae668d7cd10901ac0efcdfa2c286a17721cc133a756&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=c0032dde6df35326&x-notion-source=api)


</details>

<details>
<summary>[Subset Sum Problem ](https://www.geeksforgeeks.org/problems/subset-sum-problem-1611555638/1)- Given an array, return true if a subset exists whose total is equal to target S</summary>
- How is this same as 0/1 Knapsack?  We are trying to include/exclude such that the sum adds up to W as in 0/1 knapsack

![Him_in_hon.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/69a1c905-9003-4298-b76e-e9be5f918415/Him_in_hon.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YCTQYQ4B%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T153031Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEH4aCXVzLXdlc3QtMiJHMEUCIQC3%2B0MvJpaSD%2BoYwS9rehNhGCl8oIXzq3HEO4LpNIiY6gIgRuF3vY2jF%2BsPrqJKyTB3e0Gt569ZNKNXeXbu%2BAdhmCEqjgQIRxAAGgw2Mzc0MjMxODM4MDUiDGb0CsBivWE2uxbYNCrrA4imdSJ3yabpo8EXRMFieN%2BXfsniZMuolbPrH2bWlVtuRLeWSgWIEr%2FrwSUzRPzRsIkZACmrMgQGfMzkGiE3SVaX6whp0NRm5PHkQFo1wpa0xBpa0ChAYtBrJmUkIdPnWLSGGmIEFmHaJH0mOj1SQBx6siig7ZhpFrf0ncRW9cu4JbwZCmEd%2FyfrViAOHM5zV5ZJKr8sIboAUNRD%2BxfeZVv%2Fdh5Tit9owoZYF6%2FjA29rGMxAImL91N6WM2sPoZ2ognt%2FKRVtA2%2FEIl7hRut%2Fj14GE5NFa7%2FkPXrNqmYSzCg0dMoZ7F9QAcG4vlupAyf8kV1426KRrc9l4cxUTC4EFjtwzCTtQe5ljjO9AZhNJl9iAAYIDyGw0sEywyxQepUdUaODSqUFajfXV%2FiMM%2FengsRMrwpGXCA7Evj1HHIUQIBLF2ulRixlu6aRbEgQkYIgZCTyY4e9%2BXr5z6m0%2Bu9KBWMz%2BXjfJkxacDjAEZjFKU1E5yDd3%2BIpK6dls7bfnR9NqtzpZMsKK0Zgaow41tdOj4YhKQ%2B8iWjOJrIUeS6tju1QZHXV4I1icqlk6kbHVoFH2G3EJp67TXVqR8NBxgAswAtAhd5CN7LBYVWhE6UrAMzCoD9g2qbNyOa8R7rxR26BWtrEx6SBbLVHr2WdMKasr9kGOpYBH80XTcLq9QFksYE25hihb0XY7RpvsICMkTGVw5qMlD2HnsVZsPH6xNG4yVU1DVQEN2X4OC3WLYA4uLamouC3fMRSCJ0UvzOliaeQy7br1U%2FXRumGgEp2IWHNyLXW6PIA%2F%2Fy1PVk1qnZIuz9a%2BBZpUYOWdv2VjdeAJ%2B43wavP5EPMX59G5ctKbK7%2Fdzls5BzcpDDIJ4Jk&X-Amz-Signature=ff6f1d3ceae2f99e6bf009cfd13438c13352e3de076908000dc7150bdc7162d1&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4e2ad8b7972b091e&x-notion-source=api)


![Sp_2_-_This_antil_the_matrix.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/dcaa4dc5-a991-44bb-b59e-488af2f5ba03/Sp_2_-_This_antil_the_matrix.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XLF2XUGN%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T153031Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEH4aCXVzLXdlc3QtMiJIMEYCIQDEAuwix4SG0rvxVTFCjCFexWz1tEGYX9%2FCXShOraIbkgIhAIRwE9gMdudl2GmOTdCvSA02FVQgW%2BVdAwQwmDcOoN76Ko4ECEcQABoMNjM3NDIzMTgzODA1IgzeVWoVdPCmd1wr%2BHMq6wPjuv8A50HisFdHtfnJv%2FbFE6KEkq9%2Fb%2FN4yiFANtwrKarTpLpyTI%2FvNOyEWN9Na7glGebDlJVDW%2FpelO6xWC5YbKiT2y3bVON55Er00Ox9wHud0B5V0owgvZgX6Nns2uTv0kuY1iT1UIZh8T163SxdJ8Gf1fsNjdINcDiF%2FMHmLrMJhreZHXFQ1wggURw5fCwR%2BTPpwrjvP11h57fMddrrXp0hKg1oZfnbyGZHbLKfzu2ThTkwFqwcnCIgAYFjcjNs%2F1C4%2BLRZJX%2BfoCgsUATY2kJlpmdng8Uw9Uyv3kxvbce9%2B0wgHjdvx1ALkLBTCBEqxwnE0rQQwYNkLKg2Pb92UjTx7R45GEMCgkosajl6MGO68EhbR0xycMQjFGOdVgx5%2BeZhuSsUwPVsJ8ZbCafEE4UHGQjRddyKyGVuStfWOu%2BMl1%2Bnn64iFMm097hJCMcHCp4UcWaV5u8%2FT1Zid3UzfAlkqKZOeA9lLHN40Jfgl3Chzd1SMaVDWiyIOy29UM6MOIfQV%2F45V%2FZUm0xIlWYYiU%2BO8SPaLL6u7ebur0zecsFSBfWodX6ZI%2BYwbTrGpt8cg8ScdlN8chox0huebI60l9a4LrCNoAIcDE5vxC0ljD54dKjYMQD7VIsfxHC4AgBvH%2BtdAOYBlBwEiDCJqq%2FZBjqVAVeUu%2BI2DW7CBvWaWgyTccgeKKhY2qzu9DLgqzrPehUmW%2BHS%2FBDMzDePGtGvvnw4w7qZi8VnmjZ6nJkBHKpiYCuzfgh7XQ1AiHbOnVt4H11i7Ss25RARX0cLSrSGsYmVhzbVO8yyZo0gs0vwaVR0BBozE01ckNyrjgS7LfHBg04PQTYDdG%2BmRHP1DwYjgOp%2F2TkR1KUp&X-Amz-Signature=0a796e90a03901103f324f6045a15039e04e277f10c6b8f8ba8fad92cdb62a50&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0301736854bc4b67&x-notion-source=api)


![IMG_5023.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/09ac20c0-ad69-4872-b088-54dbf4149c88/IMG_5023.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XLF2XUGN%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T153031Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEH4aCXVzLXdlc3QtMiJIMEYCIQDEAuwix4SG0rvxVTFCjCFexWz1tEGYX9%2FCXShOraIbkgIhAIRwE9gMdudl2GmOTdCvSA02FVQgW%2BVdAwQwmDcOoN76Ko4ECEcQABoMNjM3NDIzMTgzODA1IgzeVWoVdPCmd1wr%2BHMq6wPjuv8A50HisFdHtfnJv%2FbFE6KEkq9%2Fb%2FN4yiFANtwrKarTpLpyTI%2FvNOyEWN9Na7glGebDlJVDW%2FpelO6xWC5YbKiT2y3bVON55Er00Ox9wHud0B5V0owgvZgX6Nns2uTv0kuY1iT1UIZh8T163SxdJ8Gf1fsNjdINcDiF%2FMHmLrMJhreZHXFQ1wggURw5fCwR%2BTPpwrjvP11h57fMddrrXp0hKg1oZfnbyGZHbLKfzu2ThTkwFqwcnCIgAYFjcjNs%2F1C4%2BLRZJX%2BfoCgsUATY2kJlpmdng8Uw9Uyv3kxvbce9%2B0wgHjdvx1ALkLBTCBEqxwnE0rQQwYNkLKg2Pb92UjTx7R45GEMCgkosajl6MGO68EhbR0xycMQjFGOdVgx5%2BeZhuSsUwPVsJ8ZbCafEE4UHGQjRddyKyGVuStfWOu%2BMl1%2Bnn64iFMm097hJCMcHCp4UcWaV5u8%2FT1Zid3UzfAlkqKZOeA9lLHN40Jfgl3Chzd1SMaVDWiyIOy29UM6MOIfQV%2F45V%2FZUm0xIlWYYiU%2BO8SPaLL6u7ebur0zecsFSBfWodX6ZI%2BYwbTrGpt8cg8ScdlN8chox0huebI60l9a4LrCNoAIcDE5vxC0ljD54dKjYMQD7VIsfxHC4AgBvH%2BtdAOYBlBwEiDCJqq%2FZBjqVAVeUu%2BI2DW7CBvWaWgyTccgeKKhY2qzu9DLgqzrPehUmW%2BHS%2FBDMzDePGtGvvnw4w7qZi8VnmjZ6nJkBHKpiYCuzfgh7XQ1AiHbOnVt4H11i7Ss25RARX0cLSrSGsYmVhzbVO8yyZo0gs0vwaVR0BBozE01ckNyrjgS7LfHBg04PQTYDdG%2BmRHP1DwYjgOp%2F2TkR1KUp&X-Amz-Signature=6a178fcbf799e7fcbedee4e3cc69b6657ee94ee725a53e336067aa949c522b3e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d852d0af4354bd83&x-notion-source=api)


</details>

<details>
<summary>[Equal Sum Partition](https://leetcode.com/problems/partition-equal-subset-sum/description/) - Given an array, return true if it can be divided into two subsets with equal sum?</summary>
- For equal sum equation becomes 2s = S where S is the target sum. s = S/2. If there is a subset equal to S/2 then the array can be divided into two subsets of equal sum. Same as Subset Sum Problem.

</details>

<details>
<summary>[Perfect Sum Problem](https://www.geeksforgeeks.org/problems/perfect-sum-problem5633/1) - Given an array, return the number of subsets with sum equal to target S</summary>
- When we needed to max profit we did max (include, exclude)
- When we needed to find if a subset exists, we did OR (include, exclude)
- To find the count we would do SUM(include, exclude) results and we return 1 whenever we find a subset so that all the 1s count.

</details>

<details>
<summary>[Minimum Subset Sum Difference](https://www.geeksforgeeks.org/problems/minimum-sum-partition3317/1) - Given an array, return the minimum possible difference between two subset sums</summary>
- We need to minimise abs(s1-s2) where s1 & s2 are two valid subset sums. s1+s2 = total sum of array
- Min abs(s1-s2) can be 0. Start from there.

</details>

<details>
<summary>WHAT TO DO WHEN WE HAVE 0s in the subset? How does the Base Condition change then?</summary>

With 0s or duplicates, specially when counting subsets, we need to account for all possible options. Example for a sum 0 the possible subsets can be not only a { } but also {0}, {0,0} 
Meaning we cannot just return from a branch when we see sum==0, go down till n==0 also and return 1 for that. 


```c++
if(n==0) return sum==0?1:0;
```


</details>

<details>
<summary>[Partitions with Given Difference](https://www.geeksforgeeks.org/problems/partitions-with-given-difference/1) - Given array, partition it into s1, s2 such that diff between them is d. Count number of such subsets.</summary>

s1+s2 = S (total Sum)
s1-s2 = d
2s1 = S + d         therefore we need count of s1s which equals (S+d)/2


</details>


### Resources

- [https://www.youtube.com/watch?v=nqowUJzG-iM&list=PL_z_8CaSLPWekqhdCPmFohncHwz8TY2Go](https://www.youtube.com/watch?v=nqowUJzG-iM&list=PL_z_8CaSLPWekqhdCPmFohncHwz8TY2Go)

### Notes (use sparingly!)

- Start with Recursive solution which is Base Condition + Choice Diagram (include/exclude)
- For Top-Down start with initialising matrix with base condition
- Convert the recursive hypothesis into a formula to fill up the remaining matrix
