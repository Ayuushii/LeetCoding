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

![New_Note.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fc30da06-f738-4c2c-a16f-77a084f018eb/New_Note.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YWTH3D77%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T161324Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEA0aCXVzLXdlc3QtMiJHMEUCIQCgX2532RkFjvdBy02JfAnvMqrN77shqZkPjgteyYqhWQIgLiBXaqZl0vqmubIxKZ5lNmc6nxKEtNC03qNERWeETdAqlwQI1f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDEBMLIRUh%2B4TOz7f%2ByrrA70m9KSQoNkR7akPeCidGczURu1g4ETJcXHMd3eYVerwyz7T4p%2BB%2BpAZ8WpAbNDEeWPkL56nbsgXIYM351yx12y18OfcD0b%2BpZrPcPT0PygWxEagG4KAYs%2Fq9TBfzRlpda7a5594xJkDv2BC44SGYEryVhkDAAAXjej9pWd8xKkOWxE%2BDBZlZ6cC0H%2F%2BsDyULW2cQzTR1qse7YEonqs6GEAMgS2HHQSiIpCYkQQZ9SkNpy9Bev5AIOUAzePFHhGB00dDXx6hJO%2Bt90MiRNY%2BHswJZzljXPrDd83JnhjvkNWa5O0tJfFw77XLQUUK660itGNc7mmrkQfCj3j0vpLR9Kvd4CmJ2NnF3TgtHBYspvw%2BGPvD%2FoQRqsmDbiivyS%2F6g90PmUU1XwHK4W5VSuBXRpaOzu8jax7cqifQ0rasDxBVJPGn5VqMzYsmDItYiuVTLC1KfD4Ng45mLc%2BSxOcO7zaPS9nUcvgwO8jpXlw01DLWdCcGUggX5DJXCwv%2BtOk9rBJpZ9glo%2FLmenYNPVFUmcvOQv2MoPmCl1c21WiH76rq4l9wiymNRfKgFztRvAniNXcrqDxNTSiJfzwzq7RnaMy%2Fcgv3fG%2BEu2aW2ABtAmV0Xt65W6n2MAd2yTrYTA8mFg7ARuRsS8g7u6O1MOvKztkGOpYBH7A2MBmwI%2FenHFkbQPhZz%2F8xnyvDcTTK1f%2FXGuzHaDDinRAM11atpCU1EvS2Ea8fxQPxDcjLY4ip48Py2DMCgXFzp0YFmdv0poCFSE2wzrSKX6%2B50f%2B6Rwd9roLUdEZCIckm3V9XGFeBt1%2FrgmILuc%2BY%2BsEVf%2F9Z53Q3w%2FJF618FEjXzEX76RBq7SK2WPPiVn6RRgQgV&X-Amz-Signature=b7649a35be137cf0e38659f6befab81f826746e11b529af9c136acd5ad82684b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=1b748318a39c497f&x-notion-source=api)


![IMG_5016.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/10332961-23e6-45c8-ac92-2ca0f365732b/IMG_5016.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YWTH3D77%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T161324Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEA0aCXVzLXdlc3QtMiJHMEUCIQCgX2532RkFjvdBy02JfAnvMqrN77shqZkPjgteyYqhWQIgLiBXaqZl0vqmubIxKZ5lNmc6nxKEtNC03qNERWeETdAqlwQI1f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDEBMLIRUh%2B4TOz7f%2ByrrA70m9KSQoNkR7akPeCidGczURu1g4ETJcXHMd3eYVerwyz7T4p%2BB%2BpAZ8WpAbNDEeWPkL56nbsgXIYM351yx12y18OfcD0b%2BpZrPcPT0PygWxEagG4KAYs%2Fq9TBfzRlpda7a5594xJkDv2BC44SGYEryVhkDAAAXjej9pWd8xKkOWxE%2BDBZlZ6cC0H%2F%2BsDyULW2cQzTR1qse7YEonqs6GEAMgS2HHQSiIpCYkQQZ9SkNpy9Bev5AIOUAzePFHhGB00dDXx6hJO%2Bt90MiRNY%2BHswJZzljXPrDd83JnhjvkNWa5O0tJfFw77XLQUUK660itGNc7mmrkQfCj3j0vpLR9Kvd4CmJ2NnF3TgtHBYspvw%2BGPvD%2FoQRqsmDbiivyS%2F6g90PmUU1XwHK4W5VSuBXRpaOzu8jax7cqifQ0rasDxBVJPGn5VqMzYsmDItYiuVTLC1KfD4Ng45mLc%2BSxOcO7zaPS9nUcvgwO8jpXlw01DLWdCcGUggX5DJXCwv%2BtOk9rBJpZ9glo%2FLmenYNPVFUmcvOQv2MoPmCl1c21WiH76rq4l9wiymNRfKgFztRvAniNXcrqDxNTSiJfzwzq7RnaMy%2Fcgv3fG%2BEu2aW2ABtAmV0Xt65W6n2MAd2yTrYTA8mFg7ARuRsS8g7u6O1MOvKztkGOpYBH7A2MBmwI%2FenHFkbQPhZz%2F8xnyvDcTTK1f%2FXGuzHaDDinRAM11atpCU1EvS2Ea8fxQPxDcjLY4ip48Py2DMCgXFzp0YFmdv0poCFSE2wzrSKX6%2B50f%2B6Rwd9roLUdEZCIckm3V9XGFeBt1%2FrgmILuc%2BY%2BsEVf%2F9Z53Q3w%2FJF618FEjXzEX76RBq7SK2WPPiVn6RRgQgV&X-Amz-Signature=d2fa669ae010b3f890139fafa3940a4a7c89c3b03f14f28932c8187cbf5029b0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=2f9a2b9310a3e8c9&x-notion-source=api)


![IMG_5018.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/71d60d4b-b1fd-4980-ad3c-eb689eca2606/IMG_5018.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YWTH3D77%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T161324Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEA0aCXVzLXdlc3QtMiJHMEUCIQCgX2532RkFjvdBy02JfAnvMqrN77shqZkPjgteyYqhWQIgLiBXaqZl0vqmubIxKZ5lNmc6nxKEtNC03qNERWeETdAqlwQI1f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDEBMLIRUh%2B4TOz7f%2ByrrA70m9KSQoNkR7akPeCidGczURu1g4ETJcXHMd3eYVerwyz7T4p%2BB%2BpAZ8WpAbNDEeWPkL56nbsgXIYM351yx12y18OfcD0b%2BpZrPcPT0PygWxEagG4KAYs%2Fq9TBfzRlpda7a5594xJkDv2BC44SGYEryVhkDAAAXjej9pWd8xKkOWxE%2BDBZlZ6cC0H%2F%2BsDyULW2cQzTR1qse7YEonqs6GEAMgS2HHQSiIpCYkQQZ9SkNpy9Bev5AIOUAzePFHhGB00dDXx6hJO%2Bt90MiRNY%2BHswJZzljXPrDd83JnhjvkNWa5O0tJfFw77XLQUUK660itGNc7mmrkQfCj3j0vpLR9Kvd4CmJ2NnF3TgtHBYspvw%2BGPvD%2FoQRqsmDbiivyS%2F6g90PmUU1XwHK4W5VSuBXRpaOzu8jax7cqifQ0rasDxBVJPGn5VqMzYsmDItYiuVTLC1KfD4Ng45mLc%2BSxOcO7zaPS9nUcvgwO8jpXlw01DLWdCcGUggX5DJXCwv%2BtOk9rBJpZ9glo%2FLmenYNPVFUmcvOQv2MoPmCl1c21WiH76rq4l9wiymNRfKgFztRvAniNXcrqDxNTSiJfzwzq7RnaMy%2Fcgv3fG%2BEu2aW2ABtAmV0Xt65W6n2MAd2yTrYTA8mFg7ARuRsS8g7u6O1MOvKztkGOpYBH7A2MBmwI%2FenHFkbQPhZz%2F8xnyvDcTTK1f%2FXGuzHaDDinRAM11atpCU1EvS2Ea8fxQPxDcjLY4ip48Py2DMCgXFzp0YFmdv0poCFSE2wzrSKX6%2B50f%2B6Rwd9roLUdEZCIckm3V9XGFeBt1%2FrgmILuc%2BY%2BsEVf%2F9Z53Q3w%2FJF618FEjXzEX76RBq7SK2WPPiVn6RRgQgV&X-Amz-Signature=b9077ab3e87b88c0fbded5594fbc3b9c251711b969f4f86bce4c519487f7223a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4540a38e90341152&x-notion-source=api)


![e0b602d1-e284-4d12-9f97-9c0da6b269fd.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/04534d47-52bd-41da-b25a-3ee7ec40f969/e0b602d1-e284-4d12-9f97-9c0da6b269fd.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46674TY3NTJ%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T161324Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAsaCXVzLXdlc3QtMiJIMEYCIQCRrbxQYM7fRcqrPewTEwf%2FiJsrmiKbGWLoUjrb%2FwAGFgIhAOcBiep%2FWaBc%2FmIf26DnfFF58EXf1nBLfSkYFwYeZ3BAKpcECNP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzhNXX96vUZoLdGqL8q6wPut%2FEZp0es6VtJ9jyH8uEZY3zN0P7xwZYD%2BQ%2BYsST9zYCsCK8mAnQr7HxLSxhK5E%2BGsvfKAQX%2F%2B2xCPEYhTERFxTGtzn9hHex84ddGVmTNd8UUPOfLliBS5otAVALd9hF8%2F2sikLML7NV2ZTOhyRIIUlobhZRrcUI6YuAvE4720EKg1bI5y3Fr%2BDJ8Wp3EnaGwdzwSE05f3OpVAoSMm%2F8qBOI10RWICexT2dkPLRaAhTy7SJpJtiRiiS39ZX4TYpffR093%2BItek4clZ%2F06RmSOeQsBgQbqVrdH6ddiHPSifIlBQaF0CYxgc6Lgzp2rxy3goMDFSeiuDJ2jqt7oj9LSUwlwAC9P5KtmdgV%2BPBVEz1p0NJ4sQ8eV%2BGY6SIqwq5DULj1jOYRSUI2BYATA%2F5cgdifjGzMo3wpb4SW0f1B5krxg8pp1vtIW2EYlXEG4tVetbZIVpXs6%2Bvr2Pme6xIeSVogMOt4m3A76rsiYHD0HGud1RpkgQvGTDeTIhhAHzqGXZjOwvEdlyrW9M8wL0hMDRAccOvTIH07CfptLEDhC8ZfoGhv1NC9cmpTk4j%2FuqGfNi4KdICiHcSoaENt%2F%2BrvAyouX%2BtQjdPSNyz2GQ9yyJDQQLGYOsPuiVeO6JBDPj3jH0KSGOnfrkGEiYTCIlc7ZBjqVAcDp6QCNckoseYqweVOHhsw75NQI7Oz69QeTnvcKa7UAy50blKJWD9kKXinLBLFQUohUqHY1%2FER9xrf0Nup7VzL3vaBKMvSN1j3HQ1tCey%2B8E46aRYGQqJWqFE3ygbZqEVl1v2LJsqC4h3tisoyZNO1ngqe%2FbVoROrF0UresSfCLG3chZbs7BVS79I32fMNBtAdSwfn7&X-Amz-Signature=6acaa3a04ee8f20aaccc27f97918c1d3b8abf6804d0f5dc020921087bcc5b5e4&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=6d32e0610067a34e&x-notion-source=api)


![IMG_5017.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/d394bc01-d8d5-4fb8-9a76-ab7046fd24f6/IMG_5017.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46674TY3NTJ%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T161324Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAsaCXVzLXdlc3QtMiJIMEYCIQCRrbxQYM7fRcqrPewTEwf%2FiJsrmiKbGWLoUjrb%2FwAGFgIhAOcBiep%2FWaBc%2FmIf26DnfFF58EXf1nBLfSkYFwYeZ3BAKpcECNP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzhNXX96vUZoLdGqL8q6wPut%2FEZp0es6VtJ9jyH8uEZY3zN0P7xwZYD%2BQ%2BYsST9zYCsCK8mAnQr7HxLSxhK5E%2BGsvfKAQX%2F%2B2xCPEYhTERFxTGtzn9hHex84ddGVmTNd8UUPOfLliBS5otAVALd9hF8%2F2sikLML7NV2ZTOhyRIIUlobhZRrcUI6YuAvE4720EKg1bI5y3Fr%2BDJ8Wp3EnaGwdzwSE05f3OpVAoSMm%2F8qBOI10RWICexT2dkPLRaAhTy7SJpJtiRiiS39ZX4TYpffR093%2BItek4clZ%2F06RmSOeQsBgQbqVrdH6ddiHPSifIlBQaF0CYxgc6Lgzp2rxy3goMDFSeiuDJ2jqt7oj9LSUwlwAC9P5KtmdgV%2BPBVEz1p0NJ4sQ8eV%2BGY6SIqwq5DULj1jOYRSUI2BYATA%2F5cgdifjGzMo3wpb4SW0f1B5krxg8pp1vtIW2EYlXEG4tVetbZIVpXs6%2Bvr2Pme6xIeSVogMOt4m3A76rsiYHD0HGud1RpkgQvGTDeTIhhAHzqGXZjOwvEdlyrW9M8wL0hMDRAccOvTIH07CfptLEDhC8ZfoGhv1NC9cmpTk4j%2FuqGfNi4KdICiHcSoaENt%2F%2BrvAyouX%2BtQjdPSNyz2GQ9yyJDQQLGYOsPuiVeO6JBDPj3jH0KSGOnfrkGEiYTCIlc7ZBjqVAcDp6QCNckoseYqweVOHhsw75NQI7Oz69QeTnvcKa7UAy50blKJWD9kKXinLBLFQUohUqHY1%2FER9xrf0Nup7VzL3vaBKMvSN1j3HQ1tCey%2B8E46aRYGQqJWqFE3ygbZqEVl1v2LJsqC4h3tisoyZNO1ngqe%2FbVoROrF0UresSfCLG3chZbs7BVS79I32fMNBtAdSwfn7&X-Amz-Signature=35f131b522e2a7470caf9aac2a5e11996654467c128d01a183c007d09c23ff2f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=b5708d44004dbb9e&x-notion-source=api)


![IMG_5019.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fbaaf07e-b836-4861-b202-a74ed548abb8/IMG_5019.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46674TY3NTJ%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T161324Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAsaCXVzLXdlc3QtMiJIMEYCIQCRrbxQYM7fRcqrPewTEwf%2FiJsrmiKbGWLoUjrb%2FwAGFgIhAOcBiep%2FWaBc%2FmIf26DnfFF58EXf1nBLfSkYFwYeZ3BAKpcECNP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzhNXX96vUZoLdGqL8q6wPut%2FEZp0es6VtJ9jyH8uEZY3zN0P7xwZYD%2BQ%2BYsST9zYCsCK8mAnQr7HxLSxhK5E%2BGsvfKAQX%2F%2B2xCPEYhTERFxTGtzn9hHex84ddGVmTNd8UUPOfLliBS5otAVALd9hF8%2F2sikLML7NV2ZTOhyRIIUlobhZRrcUI6YuAvE4720EKg1bI5y3Fr%2BDJ8Wp3EnaGwdzwSE05f3OpVAoSMm%2F8qBOI10RWICexT2dkPLRaAhTy7SJpJtiRiiS39ZX4TYpffR093%2BItek4clZ%2F06RmSOeQsBgQbqVrdH6ddiHPSifIlBQaF0CYxgc6Lgzp2rxy3goMDFSeiuDJ2jqt7oj9LSUwlwAC9P5KtmdgV%2BPBVEz1p0NJ4sQ8eV%2BGY6SIqwq5DULj1jOYRSUI2BYATA%2F5cgdifjGzMo3wpb4SW0f1B5krxg8pp1vtIW2EYlXEG4tVetbZIVpXs6%2Bvr2Pme6xIeSVogMOt4m3A76rsiYHD0HGud1RpkgQvGTDeTIhhAHzqGXZjOwvEdlyrW9M8wL0hMDRAccOvTIH07CfptLEDhC8ZfoGhv1NC9cmpTk4j%2FuqGfNi4KdICiHcSoaENt%2F%2BrvAyouX%2BtQjdPSNyz2GQ9yyJDQQLGYOsPuiVeO6JBDPj3jH0KSGOnfrkGEiYTCIlc7ZBjqVAcDp6QCNckoseYqweVOHhsw75NQI7Oz69QeTnvcKa7UAy50blKJWD9kKXinLBLFQUohUqHY1%2FER9xrf0Nup7VzL3vaBKMvSN1j3HQ1tCey%2B8E46aRYGQqJWqFE3ygbZqEVl1v2LJsqC4h3tisoyZNO1ngqe%2FbVoROrF0UresSfCLG3chZbs7BVS79I32fMNBtAdSwfn7&X-Amz-Signature=d601ccade1297d18e5bcb2d01576e3a2b4d1d739e30bbd87a0811f0f20bf189a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=573a27875f95219f&x-notion-source=api)


![43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/800820a1-f0c0-432c-bc83-8a0f01a31eb4/43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46674TY3NTJ%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T161324Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAsaCXVzLXdlc3QtMiJIMEYCIQCRrbxQYM7fRcqrPewTEwf%2FiJsrmiKbGWLoUjrb%2FwAGFgIhAOcBiep%2FWaBc%2FmIf26DnfFF58EXf1nBLfSkYFwYeZ3BAKpcECNP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzhNXX96vUZoLdGqL8q6wPut%2FEZp0es6VtJ9jyH8uEZY3zN0P7xwZYD%2BQ%2BYsST9zYCsCK8mAnQr7HxLSxhK5E%2BGsvfKAQX%2F%2B2xCPEYhTERFxTGtzn9hHex84ddGVmTNd8UUPOfLliBS5otAVALd9hF8%2F2sikLML7NV2ZTOhyRIIUlobhZRrcUI6YuAvE4720EKg1bI5y3Fr%2BDJ8Wp3EnaGwdzwSE05f3OpVAoSMm%2F8qBOI10RWICexT2dkPLRaAhTy7SJpJtiRiiS39ZX4TYpffR093%2BItek4clZ%2F06RmSOeQsBgQbqVrdH6ddiHPSifIlBQaF0CYxgc6Lgzp2rxy3goMDFSeiuDJ2jqt7oj9LSUwlwAC9P5KtmdgV%2BPBVEz1p0NJ4sQ8eV%2BGY6SIqwq5DULj1jOYRSUI2BYATA%2F5cgdifjGzMo3wpb4SW0f1B5krxg8pp1vtIW2EYlXEG4tVetbZIVpXs6%2Bvr2Pme6xIeSVogMOt4m3A76rsiYHD0HGud1RpkgQvGTDeTIhhAHzqGXZjOwvEdlyrW9M8wL0hMDRAccOvTIH07CfptLEDhC8ZfoGhv1NC9cmpTk4j%2FuqGfNi4KdICiHcSoaENt%2F%2BrvAyouX%2BtQjdPSNyz2GQ9yyJDQQLGYOsPuiVeO6JBDPj3jH0KSGOnfrkGEiYTCIlc7ZBjqVAcDp6QCNckoseYqweVOHhsw75NQI7Oz69QeTnvcKa7UAy50blKJWD9kKXinLBLFQUohUqHY1%2FER9xrf0Nup7VzL3vaBKMvSN1j3HQ1tCey%2B8E46aRYGQqJWqFE3ygbZqEVl1v2LJsqC4h3tisoyZNO1ngqe%2FbVoROrF0UresSfCLG3chZbs7BVS79I32fMNBtAdSwfn7&X-Amz-Signature=c22586ba2c619eb1f9735450ac3f0e1e2b1460a916f07ace52ea4ec9608be17c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=8f88e8ef341c31b4&x-notion-source=api)


</details>

<details>
<summary>[Subset Sum Problem ](https://www.geeksforgeeks.org/problems/subset-sum-problem-1611555638/1)- Given an array, return true if a subset exists whose total is equal to target S</summary>
- How is this same as 0/1 Knapsack?  We are trying to include/exclude such that the sum adds up to W as in 0/1 knapsack

![Him_in_hon.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/69a1c905-9003-4298-b76e-e9be5f918415/Him_in_hon.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WQZ45CCK%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T161325Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAsaCXVzLXdlc3QtMiJHMEUCIQD4IXzUszSWDTC%2B2usujmBODiX77TQKdwspXRdrUYTmWAIgfN32mhQdnhiJFyeEbixttEl%2FHUr4c77aIrGpV5KQqLUqlwQI1P%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDP4%2BWKEWMmeLBw8ulSrrA6jxNboTksu%2B5V%2BmY5BP%2F7uyb0arLPOOBZh%2Bq9tAGpxtTRRmkEIgvL9ON8ktLTOcEdnCJR%2BZA91ML5mWwcyjzbm8%2FmgPBOknfMrEb5qOUcXi9E%2BTxvCZIc9EzzepgedDMf5%2BZwPR7QPI89NPtUvUxofcWdbuA9lVJqKA0h6cwFqWp9owDmimU5h6z%2BdqpPkmXI76A4m4IqmCl29SB4UAQNRSSLYbYjHefnJP2U8vkTEK9fqZqbNA9IQGv4J2chChT7nQZTUTKFqWNx1KDPcWroavDNZHPmJ0CFmhd9TWQAcCOYy5Y%2BGR34Cbuj%2Bl%2F7eAitRVAxIfIg0f%2FAc1yfKSGWzNOWvsfHdnSalnOy9ZcQ0seZYdpN2dyNWGBZJI7OC%2BYf5iRcEmy0XhRmsklC8xK1TbZAhNMVCjzb1HzdIV16%2FIyomDTUCX%2BfjhcDdNowu3vi7Fni%2Fjmg5aafQQ%2F66qH%2B4BnegTP0LkH6W9D50oxYILwRdVELKGlsLdx45mzbYHggVbtYEjko30ZK2uesHcPwR4lgjB%2B0G6Eazc4ekkb0hx7k2XgFpHHTE9ErLgThbkimzip2jfoIQfJRp8jzn6K4zbUvtTV2chBu419Z6cVXu8uNvtSQOh0bd3ZcYB4Sq7ZuT3X1%2B4nOgxiMIEMKWsztkGOpYByrO36NK%2FLDHpkh8VBnRw8z7HV6m1qekCCKASTx8nORUbSJ5RuBDD1qjX1xnJQHMqEKzouz21QRPvl3P9Zq%2BRPAflkRRaw9%2BEgSc8cKXwQlcLa4vfkC4VjUWENQgs%2FoUsDSQGziCrXeuNK4Z0rSVcoPA0vbi6m5l1Nmrvuxh8nL2Svh1xlrSjN0lXRQb3qVDULQB%2BNwko&X-Amz-Signature=0824c4c7d85ec496ad919fd5270487069e7df7e2cc38b5cc50b5f2d1059d5c41&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0ef73d85337e5b2f&x-notion-source=api)


![Sp_2_-_This_antil_the_matrix.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/dcaa4dc5-a991-44bb-b59e-488af2f5ba03/Sp_2_-_This_antil_the_matrix.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663YZ4WLZM%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T161325Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAsaCXVzLXdlc3QtMiJHMEUCICG8oXEu3b%2F29%2BDyvsRvXp9rbUTBVVni0lUjg9VVHc8UAiEAmHRrlRUbupZzYkz1HszCq6DOSxzIsdEz7EOs%2FcxmwSIqlwQI0%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDLPbW1mq3TUqrrts9CrrA1d5Av0tIru1fDtRyp%2FMkYOGxcsmCRlv8WhRaeT6dRL%2FYnUSn9cU5ffA7CXSTfKwGbXGNw5ZPADGBQ03B7X8Ik6IkQ2sDCHWzJu0M1nD0HNKYwQBuWdYE04q6Kdij4%2Fxb8W5fz%2BnvI0KCYBzwCyFujjvc1%2BfPsWf%2BtvxUysl5A6IcetuTl3n813dbz2Z3GxJAKlQjy%2Bk3y1ePiuM2vZviekyC4idH9vVoQcFdIhfIXRJa1Rpt7NcKCVpHuEckNz5x4vW6U0S0uQE03cz8bIiPHtUuwoTYCvnN5ZXsZGvwNFFbBRDM2SKmSXl0szuedU8K9Q1ngq9LfONlCQe9D81S6B08fGf4KeOtdVlJh3jag6xY9hQvgYpXb8vnYIpnmCK1kpubIVVm9su%2BtRMHJlalDcDA7xjVO5xYbFGqF718JcWO%2Bu0wU6sGtWFqdu6KdTcc4A0aIYQXLF2EYYMLpUTffsAdWLk9Ngiz2i3u3x5pXM0FAzzMkt0Q7krXtbw%2FNo0QZe7K0Nb3P%2BfFKab6pQKnYBIkL8fC5%2BxWm0CcIAF4GTVc8S%2BJ2grth8bNm1wdf1Z5flJQWVXDNumwqXs8C7tdYrMNUwzbakh4%2FTDEyShPWQcNT8ekzHWuKrjJuyDoQ07%2BTAA%2BQ%2B5mc%2FITLE8MLOtztkGOpYBXWKyXqHRq0h2O5gSblwYtiuwsk%2BEsrnNQkVeFvXI12bvfligrtc1Iz8TTCqs8S6DbkW%2FLJXeuh%2FDjX8C5Iq7m6CrbZSzwo5CgLKEnhEf0HigimxV%2BxM5%2FRTUtZzk%2FYE%2Bq%2FJ%2FCt%2FmATj7qhku3Ea5HERB45o5m4exTXgZweIenS5rR7siifqJngudx%2B%2FdhTf5EdAlYiJx&X-Amz-Signature=44eda51cd028173761bf03e5402f907566b3a58ce16ba1d1261c9d37471fc614&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ac35ef9cc903ae43&x-notion-source=api)


![IMG_5023.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/09ac20c0-ad69-4872-b088-54dbf4149c88/IMG_5023.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663YZ4WLZM%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T161325Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAsaCXVzLXdlc3QtMiJHMEUCICG8oXEu3b%2F29%2BDyvsRvXp9rbUTBVVni0lUjg9VVHc8UAiEAmHRrlRUbupZzYkz1HszCq6DOSxzIsdEz7EOs%2FcxmwSIqlwQI0%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDLPbW1mq3TUqrrts9CrrA1d5Av0tIru1fDtRyp%2FMkYOGxcsmCRlv8WhRaeT6dRL%2FYnUSn9cU5ffA7CXSTfKwGbXGNw5ZPADGBQ03B7X8Ik6IkQ2sDCHWzJu0M1nD0HNKYwQBuWdYE04q6Kdij4%2Fxb8W5fz%2BnvI0KCYBzwCyFujjvc1%2BfPsWf%2BtvxUysl5A6IcetuTl3n813dbz2Z3GxJAKlQjy%2Bk3y1ePiuM2vZviekyC4idH9vVoQcFdIhfIXRJa1Rpt7NcKCVpHuEckNz5x4vW6U0S0uQE03cz8bIiPHtUuwoTYCvnN5ZXsZGvwNFFbBRDM2SKmSXl0szuedU8K9Q1ngq9LfONlCQe9D81S6B08fGf4KeOtdVlJh3jag6xY9hQvgYpXb8vnYIpnmCK1kpubIVVm9su%2BtRMHJlalDcDA7xjVO5xYbFGqF718JcWO%2Bu0wU6sGtWFqdu6KdTcc4A0aIYQXLF2EYYMLpUTffsAdWLk9Ngiz2i3u3x5pXM0FAzzMkt0Q7krXtbw%2FNo0QZe7K0Nb3P%2BfFKab6pQKnYBIkL8fC5%2BxWm0CcIAF4GTVc8S%2BJ2grth8bNm1wdf1Z5flJQWVXDNumwqXs8C7tdYrMNUwzbakh4%2FTDEyShPWQcNT8ekzHWuKrjJuyDoQ07%2BTAA%2BQ%2B5mc%2FITLE8MLOtztkGOpYBXWKyXqHRq0h2O5gSblwYtiuwsk%2BEsrnNQkVeFvXI12bvfligrtc1Iz8TTCqs8S6DbkW%2FLJXeuh%2FDjX8C5Iq7m6CrbZSzwo5CgLKEnhEf0HigimxV%2BxM5%2FRTUtZzk%2FYE%2Bq%2FJ%2FCt%2FmATj7qhku3Ea5HERB45o5m4exTXgZweIenS5rR7siifqJngudx%2B%2FdhTf5EdAlYiJx&X-Amz-Signature=b5329d7c27384bf04accc33ec5a55e26e342ffc6b6004c40951fc7aadc5697c9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d416dcace2864c38&x-notion-source=api)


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
