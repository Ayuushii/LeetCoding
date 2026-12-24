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

![New_Note.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fc30da06-f738-4c2c-a16f-77a084f018eb/New_Note.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665NZJ6OLD%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T152612Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIEGd%2BORih0bShu6KuAnmQPXnZmiLaCAlp%2FeUZe%2FhUO%2BhAiAnl7BW9sJ%2F%2BldKh59%2F8QYx8ysgD3BbVU9wq6gjuMMdkCqOBAhbEAAaDDYzNzQyMzE4MzgwNSIM6LbHgMEqvhLE9w%2BIKusDfdHbfkYCF14bp%2BevAkXlacZCsPhLV1Qpc5fsN3uO%2FxJwGgXEn4etli3UeEjp1Sk34RhgZll1%2BdxoE3KH6kC7%2BLTc8M2JjZJmdUmqAUKfp1H8CVeNh%2BmIQdSg61iYf%2BQo1MHT7mGLOmmgh77a7NHgrw%2BciL9M0ty8zNSHqa4WQs8kGen5bVwTyt6yO2ybMhVn%2BVrSd2EoL5fPTcXGueUNl%2FwonhYwvva2EmRNQbZ4H1qDhnnWb%2FJEWCE1Uga%2BdycQGwQNZiihreqC64U83WYQ%2FRncZgJBuB0WdO56f382wWMhKmQzOZT3UftADw49sHsPZlRPUcc7KIxjRlt6iNSbopuaP4SiHA3Mm4KCRYxSbFaApU3kDKrXFAlhZGEFemuVlyIRWvXOTr%2BheSb8HCd6Uj9IAfytrc0x6QR6Q8h%2FbQm2z8ser54%2FjRteACarBwsKT2HcfO4GPKiIvH1KzfSkzitR8c84KEehM%2BI0F2aY%2BvODc4WjG7aIJZeoXuky0TPXbzfdOk3Li9Gbl37mWhOmUVcQ4J7qbw5DLoufziUQGEwFXfnTWvCxhQ8xa55pu7spgZsz0MZxaEx0CPLOvsN20ypRhKCjYPAYj%2FMKk8evFIg3sZNYTE5554%2BGQzdc883sMzZEpkpvJ%2FZuItUw9tiz2QY6lwG3s%2FIfYuWlSFbwzxdjeE7jbMTtGWUH5ennvZnbF%2B5gxW%2F%2BOAoDOwIWxKSH3OQ2OoGKklnVYZfa76J96vwrXN6vj17raYSy%2By686SZBRBefiePxFNFx0H%2FDhjPoFaM5LekWvqQaiUYL2SbK5WGPan19pB%2BWi3wZQjNtdw92ukEICuMIThbnzk1BmCtzpbEmwlHITYb1RjUF&X-Amz-Signature=4f3f55a756d493a88ccde4b76d20594c1b2e065b588ba833a0aeb4bf9b3bbe6d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=5e075b7d7a8a4fe7&x-notion-source=api)


![IMG_5016.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/10332961-23e6-45c8-ac92-2ca0f365732b/IMG_5016.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665NZJ6OLD%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T152612Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIEGd%2BORih0bShu6KuAnmQPXnZmiLaCAlp%2FeUZe%2FhUO%2BhAiAnl7BW9sJ%2F%2BldKh59%2F8QYx8ysgD3BbVU9wq6gjuMMdkCqOBAhbEAAaDDYzNzQyMzE4MzgwNSIM6LbHgMEqvhLE9w%2BIKusDfdHbfkYCF14bp%2BevAkXlacZCsPhLV1Qpc5fsN3uO%2FxJwGgXEn4etli3UeEjp1Sk34RhgZll1%2BdxoE3KH6kC7%2BLTc8M2JjZJmdUmqAUKfp1H8CVeNh%2BmIQdSg61iYf%2BQo1MHT7mGLOmmgh77a7NHgrw%2BciL9M0ty8zNSHqa4WQs8kGen5bVwTyt6yO2ybMhVn%2BVrSd2EoL5fPTcXGueUNl%2FwonhYwvva2EmRNQbZ4H1qDhnnWb%2FJEWCE1Uga%2BdycQGwQNZiihreqC64U83WYQ%2FRncZgJBuB0WdO56f382wWMhKmQzOZT3UftADw49sHsPZlRPUcc7KIxjRlt6iNSbopuaP4SiHA3Mm4KCRYxSbFaApU3kDKrXFAlhZGEFemuVlyIRWvXOTr%2BheSb8HCd6Uj9IAfytrc0x6QR6Q8h%2FbQm2z8ser54%2FjRteACarBwsKT2HcfO4GPKiIvH1KzfSkzitR8c84KEehM%2BI0F2aY%2BvODc4WjG7aIJZeoXuky0TPXbzfdOk3Li9Gbl37mWhOmUVcQ4J7qbw5DLoufziUQGEwFXfnTWvCxhQ8xa55pu7spgZsz0MZxaEx0CPLOvsN20ypRhKCjYPAYj%2FMKk8evFIg3sZNYTE5554%2BGQzdc883sMzZEpkpvJ%2FZuItUw9tiz2QY6lwG3s%2FIfYuWlSFbwzxdjeE7jbMTtGWUH5ennvZnbF%2B5gxW%2F%2BOAoDOwIWxKSH3OQ2OoGKklnVYZfa76J96vwrXN6vj17raYSy%2By686SZBRBefiePxFNFx0H%2FDhjPoFaM5LekWvqQaiUYL2SbK5WGPan19pB%2BWi3wZQjNtdw92ukEICuMIThbnzk1BmCtzpbEmwlHITYb1RjUF&X-Amz-Signature=ad55b6cae7d3a343fcb44325ddadb9b69fa1696eaa624d8244c85279a259e8a0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=e8458dbc59676aca&x-notion-source=api)


![IMG_5018.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/71d60d4b-b1fd-4980-ad3c-eb689eca2606/IMG_5018.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665NZJ6OLD%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T152612Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIEGd%2BORih0bShu6KuAnmQPXnZmiLaCAlp%2FeUZe%2FhUO%2BhAiAnl7BW9sJ%2F%2BldKh59%2F8QYx8ysgD3BbVU9wq6gjuMMdkCqOBAhbEAAaDDYzNzQyMzE4MzgwNSIM6LbHgMEqvhLE9w%2BIKusDfdHbfkYCF14bp%2BevAkXlacZCsPhLV1Qpc5fsN3uO%2FxJwGgXEn4etli3UeEjp1Sk34RhgZll1%2BdxoE3KH6kC7%2BLTc8M2JjZJmdUmqAUKfp1H8CVeNh%2BmIQdSg61iYf%2BQo1MHT7mGLOmmgh77a7NHgrw%2BciL9M0ty8zNSHqa4WQs8kGen5bVwTyt6yO2ybMhVn%2BVrSd2EoL5fPTcXGueUNl%2FwonhYwvva2EmRNQbZ4H1qDhnnWb%2FJEWCE1Uga%2BdycQGwQNZiihreqC64U83WYQ%2FRncZgJBuB0WdO56f382wWMhKmQzOZT3UftADw49sHsPZlRPUcc7KIxjRlt6iNSbopuaP4SiHA3Mm4KCRYxSbFaApU3kDKrXFAlhZGEFemuVlyIRWvXOTr%2BheSb8HCd6Uj9IAfytrc0x6QR6Q8h%2FbQm2z8ser54%2FjRteACarBwsKT2HcfO4GPKiIvH1KzfSkzitR8c84KEehM%2BI0F2aY%2BvODc4WjG7aIJZeoXuky0TPXbzfdOk3Li9Gbl37mWhOmUVcQ4J7qbw5DLoufziUQGEwFXfnTWvCxhQ8xa55pu7spgZsz0MZxaEx0CPLOvsN20ypRhKCjYPAYj%2FMKk8evFIg3sZNYTE5554%2BGQzdc883sMzZEpkpvJ%2FZuItUw9tiz2QY6lwG3s%2FIfYuWlSFbwzxdjeE7jbMTtGWUH5ennvZnbF%2B5gxW%2F%2BOAoDOwIWxKSH3OQ2OoGKklnVYZfa76J96vwrXN6vj17raYSy%2By686SZBRBefiePxFNFx0H%2FDhjPoFaM5LekWvqQaiUYL2SbK5WGPan19pB%2BWi3wZQjNtdw92ukEICuMIThbnzk1BmCtzpbEmwlHITYb1RjUF&X-Amz-Signature=ed6a7fb220f8d55583202e3f57f633f5301695215d010053afcb7e24f6e8a532&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=80205dd827ac9929&x-notion-source=api)


![e0b602d1-e284-4d12-9f97-9c0da6b269fd.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/04534d47-52bd-41da-b25a-3ee7ec40f969/e0b602d1-e284-4d12-9f97-9c0da6b269fd.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QSHZYZQT%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T152612Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIB89lOzk1BVea9txGwqU9EdqDZDZRZW0W5Nk8iWmuPHxAiBkeA796PiqP453KSGM5CDPX9gBernCSkioCYmoM3meDCqOBAhaEAAaDDYzNzQyMzE4MzgwNSIMVhnN3vPmHYdQ08G6KusDeS6Qml5al1iQ1uNHU1eeXl5lfv4QodHkSMkv%2BmGV3tQaArERqSyrjEeA4B71OibiHvaMoRtszKkayLNqafIGkOjD2m7kpRY9LRA4XgHeAsr63fC9%2FyipnztuBpB%2Fse4bqilVSHgw%2FZ9bWoh%2F0VXw1E1K3A5iY4hn5CuzXXQmBUkUMAFCd%2FssRDEPIsZb6hVGLokEeBsb%2B68ZTxoaMGgeysNmUwe00c1GrPAVUuBhjjj909nvqM4LpCY4iEp2VIHdCAFKtNQdfcQ6rBfBHqe9EV2GzbHozTyB18PDbI155vBSOAJC2%2BgPFpr5mIvmo%2BtRYabvXS9xUgmqretQl0dMRTaNCIVISUg4f28HTUQ00MoTqIaMJXB3d83gpGEVonwFCRG1HVwbq1mjwmULRA3eU%2Bj%2BuqVWZxsD58HC6y0coP2GTTpl1ImjNJ9Fxec7OPEKhefyLc2B2uE%2FQfuvyBkhvN2q8gcEZrExuEruN3jUQ0Xbagh8P6e8rAnL4%2FJgdVvjlAgpzI%2BeGYTNa9KsYGNI%2FeGwNYNItmOSDgT6u2j6S4lxEHDWFDAStNyXSE662dA2vGCv47aLvdBL98tAi99EOWcdVLCrJGOUDJ5vC7eJ8%2FSivn67oPybtuMtLeQTeDClrgSuiNKUt7H9T88wxtGz2QY6lwGI%2FC8QIO%2BadL68Og28VKYdkSpdyzrLUczbAN04H%2FUmTKVZti9XmJ5o%2BNP2zS%2BuBgZPhLTPLKBF9snOCsBKAHL%2BNlBOuX%2BUdLEuIma6WdCOSmIs5gKJXSqFYR%2BR2T%2FZwB85uoRBUGNcLOLXxVnLp6%2FrccNPXPBhJxSF4XpfN8bvQud7nLP7LcpsyRKqe59VadVDQPKVdLYI&X-Amz-Signature=3ad210ae15d4e7f5c9388c2a8d445e59c6ec9c8f7e2f8b30f8ae6551f56a2aa4&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=6465f966e2dd6231&x-notion-source=api)


![IMG_5017.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/d394bc01-d8d5-4fb8-9a76-ab7046fd24f6/IMG_5017.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QSHZYZQT%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T152612Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIB89lOzk1BVea9txGwqU9EdqDZDZRZW0W5Nk8iWmuPHxAiBkeA796PiqP453KSGM5CDPX9gBernCSkioCYmoM3meDCqOBAhaEAAaDDYzNzQyMzE4MzgwNSIMVhnN3vPmHYdQ08G6KusDeS6Qml5al1iQ1uNHU1eeXl5lfv4QodHkSMkv%2BmGV3tQaArERqSyrjEeA4B71OibiHvaMoRtszKkayLNqafIGkOjD2m7kpRY9LRA4XgHeAsr63fC9%2FyipnztuBpB%2Fse4bqilVSHgw%2FZ9bWoh%2F0VXw1E1K3A5iY4hn5CuzXXQmBUkUMAFCd%2FssRDEPIsZb6hVGLokEeBsb%2B68ZTxoaMGgeysNmUwe00c1GrPAVUuBhjjj909nvqM4LpCY4iEp2VIHdCAFKtNQdfcQ6rBfBHqe9EV2GzbHozTyB18PDbI155vBSOAJC2%2BgPFpr5mIvmo%2BtRYabvXS9xUgmqretQl0dMRTaNCIVISUg4f28HTUQ00MoTqIaMJXB3d83gpGEVonwFCRG1HVwbq1mjwmULRA3eU%2Bj%2BuqVWZxsD58HC6y0coP2GTTpl1ImjNJ9Fxec7OPEKhefyLc2B2uE%2FQfuvyBkhvN2q8gcEZrExuEruN3jUQ0Xbagh8P6e8rAnL4%2FJgdVvjlAgpzI%2BeGYTNa9KsYGNI%2FeGwNYNItmOSDgT6u2j6S4lxEHDWFDAStNyXSE662dA2vGCv47aLvdBL98tAi99EOWcdVLCrJGOUDJ5vC7eJ8%2FSivn67oPybtuMtLeQTeDClrgSuiNKUt7H9T88wxtGz2QY6lwGI%2FC8QIO%2BadL68Og28VKYdkSpdyzrLUczbAN04H%2FUmTKVZti9XmJ5o%2BNP2zS%2BuBgZPhLTPLKBF9snOCsBKAHL%2BNlBOuX%2BUdLEuIma6WdCOSmIs5gKJXSqFYR%2BR2T%2FZwB85uoRBUGNcLOLXxVnLp6%2FrccNPXPBhJxSF4XpfN8bvQud7nLP7LcpsyRKqe59VadVDQPKVdLYI&X-Amz-Signature=41ff63b092d9a7267abc5cdd7fc413f80b3bf2edd88d5f182e9a00e26840a8d2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=35401f688b21cded&x-notion-source=api)


![IMG_5019.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fbaaf07e-b836-4861-b202-a74ed548abb8/IMG_5019.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QSHZYZQT%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T152612Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIB89lOzk1BVea9txGwqU9EdqDZDZRZW0W5Nk8iWmuPHxAiBkeA796PiqP453KSGM5CDPX9gBernCSkioCYmoM3meDCqOBAhaEAAaDDYzNzQyMzE4MzgwNSIMVhnN3vPmHYdQ08G6KusDeS6Qml5al1iQ1uNHU1eeXl5lfv4QodHkSMkv%2BmGV3tQaArERqSyrjEeA4B71OibiHvaMoRtszKkayLNqafIGkOjD2m7kpRY9LRA4XgHeAsr63fC9%2FyipnztuBpB%2Fse4bqilVSHgw%2FZ9bWoh%2F0VXw1E1K3A5iY4hn5CuzXXQmBUkUMAFCd%2FssRDEPIsZb6hVGLokEeBsb%2B68ZTxoaMGgeysNmUwe00c1GrPAVUuBhjjj909nvqM4LpCY4iEp2VIHdCAFKtNQdfcQ6rBfBHqe9EV2GzbHozTyB18PDbI155vBSOAJC2%2BgPFpr5mIvmo%2BtRYabvXS9xUgmqretQl0dMRTaNCIVISUg4f28HTUQ00MoTqIaMJXB3d83gpGEVonwFCRG1HVwbq1mjwmULRA3eU%2Bj%2BuqVWZxsD58HC6y0coP2GTTpl1ImjNJ9Fxec7OPEKhefyLc2B2uE%2FQfuvyBkhvN2q8gcEZrExuEruN3jUQ0Xbagh8P6e8rAnL4%2FJgdVvjlAgpzI%2BeGYTNa9KsYGNI%2FeGwNYNItmOSDgT6u2j6S4lxEHDWFDAStNyXSE662dA2vGCv47aLvdBL98tAi99EOWcdVLCrJGOUDJ5vC7eJ8%2FSivn67oPybtuMtLeQTeDClrgSuiNKUt7H9T88wxtGz2QY6lwGI%2FC8QIO%2BadL68Og28VKYdkSpdyzrLUczbAN04H%2FUmTKVZti9XmJ5o%2BNP2zS%2BuBgZPhLTPLKBF9snOCsBKAHL%2BNlBOuX%2BUdLEuIma6WdCOSmIs5gKJXSqFYR%2BR2T%2FZwB85uoRBUGNcLOLXxVnLp6%2FrccNPXPBhJxSF4XpfN8bvQud7nLP7LcpsyRKqe59VadVDQPKVdLYI&X-Amz-Signature=1b9ff83651639635ddd42de5eafcb13931f9ba6b3faa5ea72c5836271fe79941&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=e11b0a15645104fc&x-notion-source=api)


![43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/800820a1-f0c0-432c-bc83-8a0f01a31eb4/43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QSHZYZQT%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T152612Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIB89lOzk1BVea9txGwqU9EdqDZDZRZW0W5Nk8iWmuPHxAiBkeA796PiqP453KSGM5CDPX9gBernCSkioCYmoM3meDCqOBAhaEAAaDDYzNzQyMzE4MzgwNSIMVhnN3vPmHYdQ08G6KusDeS6Qml5al1iQ1uNHU1eeXl5lfv4QodHkSMkv%2BmGV3tQaArERqSyrjEeA4B71OibiHvaMoRtszKkayLNqafIGkOjD2m7kpRY9LRA4XgHeAsr63fC9%2FyipnztuBpB%2Fse4bqilVSHgw%2FZ9bWoh%2F0VXw1E1K3A5iY4hn5CuzXXQmBUkUMAFCd%2FssRDEPIsZb6hVGLokEeBsb%2B68ZTxoaMGgeysNmUwe00c1GrPAVUuBhjjj909nvqM4LpCY4iEp2VIHdCAFKtNQdfcQ6rBfBHqe9EV2GzbHozTyB18PDbI155vBSOAJC2%2BgPFpr5mIvmo%2BtRYabvXS9xUgmqretQl0dMRTaNCIVISUg4f28HTUQ00MoTqIaMJXB3d83gpGEVonwFCRG1HVwbq1mjwmULRA3eU%2Bj%2BuqVWZxsD58HC6y0coP2GTTpl1ImjNJ9Fxec7OPEKhefyLc2B2uE%2FQfuvyBkhvN2q8gcEZrExuEruN3jUQ0Xbagh8P6e8rAnL4%2FJgdVvjlAgpzI%2BeGYTNa9KsYGNI%2FeGwNYNItmOSDgT6u2j6S4lxEHDWFDAStNyXSE662dA2vGCv47aLvdBL98tAi99EOWcdVLCrJGOUDJ5vC7eJ8%2FSivn67oPybtuMtLeQTeDClrgSuiNKUt7H9T88wxtGz2QY6lwGI%2FC8QIO%2BadL68Og28VKYdkSpdyzrLUczbAN04H%2FUmTKVZti9XmJ5o%2BNP2zS%2BuBgZPhLTPLKBF9snOCsBKAHL%2BNlBOuX%2BUdLEuIma6WdCOSmIs5gKJXSqFYR%2BR2T%2FZwB85uoRBUGNcLOLXxVnLp6%2FrccNPXPBhJxSF4XpfN8bvQud7nLP7LcpsyRKqe59VadVDQPKVdLYI&X-Amz-Signature=821af5ed621ff1e9576d98516070af7858cdfd0454e7d6d5734256513647528d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=f7de0da8e6aa9f61&x-notion-source=api)


</details>

<details>
<summary>[Subset Sum Problem ](https://www.geeksforgeeks.org/problems/subset-sum-problem-1611555638/1)- Given an array, return true if a subset exists whose total is equal to target S</summary>
- How is this same as 0/1 Knapsack?  We are trying to include/exclude such that the sum adds up to W as in 0/1 knapsack

![Him_in_hon.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/69a1c905-9003-4298-b76e-e9be5f918415/Him_in_hon.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XQK75ABJ%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T152613Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCWjIRqm0wZ9tKZKc5PmA3RROEuV1lRVum105gD%2BmH8jwIhAJOz4pLMHrXFGHTzj%2B0qQhCfbO%2BcRgIyknFNEz6z9H%2FrKo4ECFoQABoMNjM3NDIzMTgzODA1IgwR3ik5GdHCYGzRXlUq6wNwZHC9gJChwl%2Fp8%2Bk0A93aHmwdgkvxvDgE61K%2F1xmiiGsaeBeg%2Bpq67FYWqohpnMP8GWh47DfGE1DWY7vPIqEBRj5UGwFAYqaYf%2B%2FyzI2Ce%2Fx%2FiNbNlBZJLtcSGbgsxl8Re7s6zP%2BknGC5SYvFPMeOjmn%2BEjKb%2B8PNeDWsCn%2BqfBe1VhWBRXL%2B%2FFihktTEYLjX%2Bmcldr2dF%2FgzHpbunvFwqdb5HydU1xJ8WRJUzSUYxNE5whq2Ap7H7krh%2FUo2y0vwgJ4CYcy6YqCuSXDC%2BHTUkd2AkD7A1e79RjC2iHz1akq5toSXUhPvv8%2FNZQv%2Bo4AGdP6CS88ykaysmQVrQpEdndudYpy28mOQy0Tqw8vB9fzwB3PkoIKqMLBrPBhTEnHu5QdqrXoF3A%2F8OYQOmJaEYUBvyjPh5nkTuD90sq01R8Bf8EfcEiK018Qlg4g0Qsmv3VaXQ1WrMvPK%2Fhthu2A0NIeT2GP2pLookMR9aoGFZ2%2BedCEfrG5QijyypkfFmdPJXWN6xbY4Pgsw1Z4X2KfkdlA%2BFdhEDV7EtQ9t3ybY5ZJJQYVGiTBVbY1NjflUdl7nXHBcwA73wEKIpf03uoB3RaQWBBZnS2zggpQMDFSFJs1z5Mio5i3ZzLHhj40MYNYS09OB%2Bk87wBjydTCu0rPZBjqVAXp3PMP%2FJbDjpJKYCXN0e0jr%2BGlKjnlFQrKdPACWMIxZeHf9KsqgyBxq6x4Ni%2B2BPU7iQSuIXlX6PRtfJwH5bKl1%2FQ%2FcB6SEyh24DIgFUgEOqT0uQBCsBIFjKMWoOkJlUXRWTzNjFHxAa9gH9CsvzWKOCRoIo%2BrF%2F9426GkgryqMlHW%2B9Ev9zPw4b0eZkmrosrvW8FCQ&X-Amz-Signature=96b8497e737e03202834aa4d42431837acbdbcbaa7c38011b659c62e55b72cb4&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=7b0d4d8a1aada6a3&x-notion-source=api)


![Sp_2_-_This_antil_the_matrix.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/dcaa4dc5-a991-44bb-b59e-488af2f5ba03/Sp_2_-_This_antil_the_matrix.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RE3VY7R2%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T152613Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCWkI6CIRsbI3di9QkR7CPBqgwRE183IHvMQwwY3ZYWuQIgcwnVTeqUzNj7mxReS7YXSkEoINJW1CeFt9B4MQlVDVgqjgQIWhAAGgw2Mzc0MjMxODM4MDUiDJvXMXj7z0oNo8kzBSrrA9%2FZbXsmYqiacau4hgmxkoUxIspYPHzauZGzJmVpSE4q5HA9UZCsWTMT%2BJvCD%2BkO96QE30NVQ9oq%2FTPlw8QHNh9saC2osxPMoGoHxGvzlayuZ8xneO97IVJ%2FUX6P5pC%2F2nDxg6SUnLliJ6XZTjAsuVG1dNSAka806v2KdShLlTTTyXwcczJcLTrJsuxEO7189ydg%2BZLGhWc5hX1h%2Bk1ZXfL2sa1aLO1cMg46oAl7W3jq4RlvdN1Fl64SRPavM4ORiimkM7LTJlc8ZsCvy9HAhbctmEyCd3dSrDNtxvj%2Fw%2BMmWGO%2BKqnKGGzm0keVoMQFcyw4fg2GI%2B2at5I5aKZ3TM7%2BLX7mfVWcqubMC644%2FADqUIpiVnclgF7%2BYalO6JjMh4lwzt53OvEilsedp1v0ObBQNvVPe7yWArgqwxgwTq6QowoJF7VxukShJvRnvYibsPrw%2FQeMf4YSMLEH%2Boou1Z141OyVZwEUVdO%2BztIdW1mjJQX9tWFAI9CxPGrJoogdMXa8hLw4WNUY4AuzwuhvGQBv0bbglT1BrjDoeIOjqC1iOsomGVH3bYHMdMxuXteeq5FVz%2BBkT2U1kmJvv6RKAk%2F3%2Bd2XwpRnNVwPdaGXdJ0BAcYbAEG%2FT4uWGkPhGWQLVwznfDyXFTdImzWeMPvWs9kGOpYBF%2FjQH29nnu6RfIGjIuz2DOANJX8ztLc3nYM%2FQgNQNE9PSuBSWRKpAPPPEBFhbk2H1%2BL85adfNnPmeoAHry%2FVt9ppaaZnKzO9cHdX1Wy3EvnCMarvhsrM7XgLFhEE68Yz93IWBFAKoJ2JxvoohEf%2Fo6BvzKCVTix1Ns%2BbsRP%2FZ37%2BCztAZLcb8oS%2FXQ2%2FPcUmnQELrS5d&X-Amz-Signature=c426a2ec3c2b7fc6311d4516545b8e7ecc4139fcdc062abefeb1a615c1aa2099&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=1623484cc6248c05&x-notion-source=api)


![IMG_5023.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/09ac20c0-ad69-4872-b088-54dbf4149c88/IMG_5023.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RE3VY7R2%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T152613Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCWkI6CIRsbI3di9QkR7CPBqgwRE183IHvMQwwY3ZYWuQIgcwnVTeqUzNj7mxReS7YXSkEoINJW1CeFt9B4MQlVDVgqjgQIWhAAGgw2Mzc0MjMxODM4MDUiDJvXMXj7z0oNo8kzBSrrA9%2FZbXsmYqiacau4hgmxkoUxIspYPHzauZGzJmVpSE4q5HA9UZCsWTMT%2BJvCD%2BkO96QE30NVQ9oq%2FTPlw8QHNh9saC2osxPMoGoHxGvzlayuZ8xneO97IVJ%2FUX6P5pC%2F2nDxg6SUnLliJ6XZTjAsuVG1dNSAka806v2KdShLlTTTyXwcczJcLTrJsuxEO7189ydg%2BZLGhWc5hX1h%2Bk1ZXfL2sa1aLO1cMg46oAl7W3jq4RlvdN1Fl64SRPavM4ORiimkM7LTJlc8ZsCvy9HAhbctmEyCd3dSrDNtxvj%2Fw%2BMmWGO%2BKqnKGGzm0keVoMQFcyw4fg2GI%2B2at5I5aKZ3TM7%2BLX7mfVWcqubMC644%2FADqUIpiVnclgF7%2BYalO6JjMh4lwzt53OvEilsedp1v0ObBQNvVPe7yWArgqwxgwTq6QowoJF7VxukShJvRnvYibsPrw%2FQeMf4YSMLEH%2Boou1Z141OyVZwEUVdO%2BztIdW1mjJQX9tWFAI9CxPGrJoogdMXa8hLw4WNUY4AuzwuhvGQBv0bbglT1BrjDoeIOjqC1iOsomGVH3bYHMdMxuXteeq5FVz%2BBkT2U1kmJvv6RKAk%2F3%2Bd2XwpRnNVwPdaGXdJ0BAcYbAEG%2FT4uWGkPhGWQLVwznfDyXFTdImzWeMPvWs9kGOpYBF%2FjQH29nnu6RfIGjIuz2DOANJX8ztLc3nYM%2FQgNQNE9PSuBSWRKpAPPPEBFhbk2H1%2BL85adfNnPmeoAHry%2FVt9ppaaZnKzO9cHdX1Wy3EvnCMarvhsrM7XgLFhEE68Yz93IWBFAKoJ2JxvoohEf%2Fo6BvzKCVTix1Ns%2BbsRP%2FZ37%2BCztAZLcb8oS%2FXQ2%2FPcUmnQELrS5d&X-Amz-Signature=c2f082506836bdf475a2a83a6958266490cb8b8873ac0b87700a23639adeb5d5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=aca78344cafcabeb&x-notion-source=api)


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
