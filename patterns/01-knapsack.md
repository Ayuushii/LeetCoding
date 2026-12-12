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

![New_Note.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fc30da06-f738-4c2c-a16f-77a084f018eb/New_Note.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TFBZFLE4%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T011015Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGYaCXVzLXdlc3QtMiJHMEUCIQDFTp26yR50HTlaIGa1EMRgMnp2J%2BoKJd2gBjRo8PF3GwIgficGuN9BB3%2BCG3Y8XLS5bMN3Xev%2F0ZOn5x7a5Yu3Gl0q%2FwMILhAAGgw2Mzc0MjMxODM4MDUiDGWCI4rSqCjDF5dGRyrcA9mYqnQYKZQa5PHQ9cJjkoOd%2BPBErK6D9TgZP%2FS37qSj1xSpDgVp1xpLUtAEiQrtUl6wnnt4t4oojnn5WF8phgbcKDmqVL%2FWgG9aNLBjJAs4Q9NhYw5JOp7PA%2FDNVKKSkp9bcsh2IwoAprR329niBuXfo%2F5r40nyhHphgxbhc5NiennzPfey1A%2BK7TeGIP5d6l6Rbt8p3koZcrYe0k8PFx77cFUxDvMXULdstQrQ17crl7F5%2F1pDjz7s3ko8gXzfwBRK7qD99rqBH6rkN5znaWjZaoJAGGAEylIsOxBGFPgSCBxpNdhtRo5esmCkoRoMcWTJvE9QfFFHoOevl75BlXra5a6yK6Sw3hRQtfYK6HuBLJBYXekf0fu3hKh6Fi1fSXwioxUIUuUcBTPNqukvxBDl67zs5mHZDb8L0ZWsvEIugQYgnpczJMAASNOEHHiDqvMkZhPtj7YaBShV7wsh811AEsoPEztcIaAFdDodMjADz72w%2BO8Lnum%2F8Qsr4BFvGrVGNsgi1pob%2BWdKK0KekbfMtAxXBx7q7lJ7tpjkwSmZmw3hP%2BsRBkexz6xq9iMuhvxDJywKA74gOKDCxANJF%2FkV%2FccDBSFIVjaAie154a8OoRw8ijogBHRK0GEKMPba8dgGOqUB0ZuWapmaJWWw7N93o9yPJmpKJWZkx2lr8eghWvZdctAl61rdiJ5AaLRvWj9Z7c7l%2FqCr7uKOUl%2BfwuJYrrNPYTrNGdsMfm5mgIebHgteg2afgRy5dzbxZ94Fcw23X1cuhd8QbuX38K%2BXfYdOH95Pn4KK7dsh5HPF4i45JlqUUtQtHIVDEMJBBgqLuWxV%2F69YbV0rz4tiU0sM4OM73pcpKXbL2sq3&X-Amz-Signature=2b0141d06c7c60db288212bec3add0f003c689b4407b37d8670bd157f3d1d939&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=970c269a872f30f9&x-notion-source=api)


![IMG_5016.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/10332961-23e6-45c8-ac92-2ca0f365732b/IMG_5016.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TFBZFLE4%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T011015Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGYaCXVzLXdlc3QtMiJHMEUCIQDFTp26yR50HTlaIGa1EMRgMnp2J%2BoKJd2gBjRo8PF3GwIgficGuN9BB3%2BCG3Y8XLS5bMN3Xev%2F0ZOn5x7a5Yu3Gl0q%2FwMILhAAGgw2Mzc0MjMxODM4MDUiDGWCI4rSqCjDF5dGRyrcA9mYqnQYKZQa5PHQ9cJjkoOd%2BPBErK6D9TgZP%2FS37qSj1xSpDgVp1xpLUtAEiQrtUl6wnnt4t4oojnn5WF8phgbcKDmqVL%2FWgG9aNLBjJAs4Q9NhYw5JOp7PA%2FDNVKKSkp9bcsh2IwoAprR329niBuXfo%2F5r40nyhHphgxbhc5NiennzPfey1A%2BK7TeGIP5d6l6Rbt8p3koZcrYe0k8PFx77cFUxDvMXULdstQrQ17crl7F5%2F1pDjz7s3ko8gXzfwBRK7qD99rqBH6rkN5znaWjZaoJAGGAEylIsOxBGFPgSCBxpNdhtRo5esmCkoRoMcWTJvE9QfFFHoOevl75BlXra5a6yK6Sw3hRQtfYK6HuBLJBYXekf0fu3hKh6Fi1fSXwioxUIUuUcBTPNqukvxBDl67zs5mHZDb8L0ZWsvEIugQYgnpczJMAASNOEHHiDqvMkZhPtj7YaBShV7wsh811AEsoPEztcIaAFdDodMjADz72w%2BO8Lnum%2F8Qsr4BFvGrVGNsgi1pob%2BWdKK0KekbfMtAxXBx7q7lJ7tpjkwSmZmw3hP%2BsRBkexz6xq9iMuhvxDJywKA74gOKDCxANJF%2FkV%2FccDBSFIVjaAie154a8OoRw8ijogBHRK0GEKMPba8dgGOqUB0ZuWapmaJWWw7N93o9yPJmpKJWZkx2lr8eghWvZdctAl61rdiJ5AaLRvWj9Z7c7l%2FqCr7uKOUl%2BfwuJYrrNPYTrNGdsMfm5mgIebHgteg2afgRy5dzbxZ94Fcw23X1cuhd8QbuX38K%2BXfYdOH95Pn4KK7dsh5HPF4i45JlqUUtQtHIVDEMJBBgqLuWxV%2F69YbV0rz4tiU0sM4OM73pcpKXbL2sq3&X-Amz-Signature=9dd304610499dff9f6ffd81149509b1bb29d20d0313a439cdf05ad7002277a57&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=51de7f0d189f0918&x-notion-source=api)


![IMG_5018.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/71d60d4b-b1fd-4980-ad3c-eb689eca2606/IMG_5018.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TFBZFLE4%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T011015Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGYaCXVzLXdlc3QtMiJHMEUCIQDFTp26yR50HTlaIGa1EMRgMnp2J%2BoKJd2gBjRo8PF3GwIgficGuN9BB3%2BCG3Y8XLS5bMN3Xev%2F0ZOn5x7a5Yu3Gl0q%2FwMILhAAGgw2Mzc0MjMxODM4MDUiDGWCI4rSqCjDF5dGRyrcA9mYqnQYKZQa5PHQ9cJjkoOd%2BPBErK6D9TgZP%2FS37qSj1xSpDgVp1xpLUtAEiQrtUl6wnnt4t4oojnn5WF8phgbcKDmqVL%2FWgG9aNLBjJAs4Q9NhYw5JOp7PA%2FDNVKKSkp9bcsh2IwoAprR329niBuXfo%2F5r40nyhHphgxbhc5NiennzPfey1A%2BK7TeGIP5d6l6Rbt8p3koZcrYe0k8PFx77cFUxDvMXULdstQrQ17crl7F5%2F1pDjz7s3ko8gXzfwBRK7qD99rqBH6rkN5znaWjZaoJAGGAEylIsOxBGFPgSCBxpNdhtRo5esmCkoRoMcWTJvE9QfFFHoOevl75BlXra5a6yK6Sw3hRQtfYK6HuBLJBYXekf0fu3hKh6Fi1fSXwioxUIUuUcBTPNqukvxBDl67zs5mHZDb8L0ZWsvEIugQYgnpczJMAASNOEHHiDqvMkZhPtj7YaBShV7wsh811AEsoPEztcIaAFdDodMjADz72w%2BO8Lnum%2F8Qsr4BFvGrVGNsgi1pob%2BWdKK0KekbfMtAxXBx7q7lJ7tpjkwSmZmw3hP%2BsRBkexz6xq9iMuhvxDJywKA74gOKDCxANJF%2FkV%2FccDBSFIVjaAie154a8OoRw8ijogBHRK0GEKMPba8dgGOqUB0ZuWapmaJWWw7N93o9yPJmpKJWZkx2lr8eghWvZdctAl61rdiJ5AaLRvWj9Z7c7l%2FqCr7uKOUl%2BfwuJYrrNPYTrNGdsMfm5mgIebHgteg2afgRy5dzbxZ94Fcw23X1cuhd8QbuX38K%2BXfYdOH95Pn4KK7dsh5HPF4i45JlqUUtQtHIVDEMJBBgqLuWxV%2F69YbV0rz4tiU0sM4OM73pcpKXbL2sq3&X-Amz-Signature=f60c45aeb9a2da816fc3c34712ae5adc2426e3863ccc142580bcef332f44e841&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=c76eb833b7b544b5&x-notion-source=api)


![e0b602d1-e284-4d12-9f97-9c0da6b269fd.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/04534d47-52bd-41da-b25a-3ee7ec40f969/e0b602d1-e284-4d12-9f97-9c0da6b269fd.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RZTA3FST%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T011015Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGYaCXVzLXdlc3QtMiJGMEQCIDsC8hAkDNoyWB%2FhBVyWqt0kePMwtinERPeGt0gmUS4CAiAq8zHRfIDVa9x39JJXeoRX25i%2FIKXopO9%2Br0j%2BTeMKBir%2FAwgvEAAaDDYzNzQyMzE4MzgwNSIMtzDeERPPLQa2Wt%2BmKtwDMqXGi5H%2BoGWwFzK0UYCEN4tP3m5kCCUoCj713y1tUOCDyIIz8C6gX003ETVOaySNUFmbXWD4hZHSpz5hX%2Bsm0emUSrEnW7IDHj6YllvI7IV9CNZm1mCoskiX1pLt43hUzcMlOrnqbTnipa0SPn4JnuWCNW2GA6BcxazXiU0L9qcF7U2rBkaYVvrbFH8LF7g3f30xGnMLqpqWAtX%2B%2BO9x05Irq%2Fm4amY0DCUg9zRb%2FF9n7y2eVMZBECcXIgD5of%2BxqcOJP1PTS2hbl10nQOjm%2FS5Tj8BgNVr7yKWJ%2F6%2BZqzhpaZya4dKLb%2FHx1Lesx6YlL9hvxZyCVjQhqdUSF4%2Be2dVqetVEnh67NVH87XNAZhttLPjfCbbKVOBlouNOxXApN35NZdZxxxTzoKiigYWanfC05bGN0gY5MVB%2FzgSBbfrGhVzy4ycAIwhGsGor1t5my%2B7ZNVOP2vAYHJ%2BrwaxERV4dXMKwpwgf9moeUwo2xRppMZOFk5dih3y68lZWteYtbG8QyV5%2FmP9OXG4C4ooiWC90xW0xmFJtJYUYtoM9DWjFEqP%2BtNVXpxmmqR1eww35JuZWS49Rxcd2oJLCGee8ZSIm4JPVkQsmBz7geI6aK2Ln%2BCfhxwaXf3iqORwww9rx2AY6pgFVh2wAuBQ1yYjkQL6hyf8vc4bUut2b0LNiYvt8RSD52RoX12RppQCu%2BZwAt5F6GSut57QO6WTxmqDZnejRgkzMc1HLUnCq7tAabrBgImqx8byfP6WBKmi0pQaSA5tkfPHSuMRRvYnuQ1Xd%2FTtg%2BVtX3FeSNS26T9QQCNThUVsp2qRPjdnlM3PtNkZKTxkg0Om2riaQ4jWQYCJRfIr0eSqIgmAkPDx8&X-Amz-Signature=d83af8eead20cd91899b3d73b8ca52f9ef98b076729e77ff86c5852fb3736480&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d95227218e3626f5&x-notion-source=api)


![IMG_5017.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/d394bc01-d8d5-4fb8-9a76-ab7046fd24f6/IMG_5017.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RZTA3FST%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T011015Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGYaCXVzLXdlc3QtMiJGMEQCIDsC8hAkDNoyWB%2FhBVyWqt0kePMwtinERPeGt0gmUS4CAiAq8zHRfIDVa9x39JJXeoRX25i%2FIKXopO9%2Br0j%2BTeMKBir%2FAwgvEAAaDDYzNzQyMzE4MzgwNSIMtzDeERPPLQa2Wt%2BmKtwDMqXGi5H%2BoGWwFzK0UYCEN4tP3m5kCCUoCj713y1tUOCDyIIz8C6gX003ETVOaySNUFmbXWD4hZHSpz5hX%2Bsm0emUSrEnW7IDHj6YllvI7IV9CNZm1mCoskiX1pLt43hUzcMlOrnqbTnipa0SPn4JnuWCNW2GA6BcxazXiU0L9qcF7U2rBkaYVvrbFH8LF7g3f30xGnMLqpqWAtX%2B%2BO9x05Irq%2Fm4amY0DCUg9zRb%2FF9n7y2eVMZBECcXIgD5of%2BxqcOJP1PTS2hbl10nQOjm%2FS5Tj8BgNVr7yKWJ%2F6%2BZqzhpaZya4dKLb%2FHx1Lesx6YlL9hvxZyCVjQhqdUSF4%2Be2dVqetVEnh67NVH87XNAZhttLPjfCbbKVOBlouNOxXApN35NZdZxxxTzoKiigYWanfC05bGN0gY5MVB%2FzgSBbfrGhVzy4ycAIwhGsGor1t5my%2B7ZNVOP2vAYHJ%2BrwaxERV4dXMKwpwgf9moeUwo2xRppMZOFk5dih3y68lZWteYtbG8QyV5%2FmP9OXG4C4ooiWC90xW0xmFJtJYUYtoM9DWjFEqP%2BtNVXpxmmqR1eww35JuZWS49Rxcd2oJLCGee8ZSIm4JPVkQsmBz7geI6aK2Ln%2BCfhxwaXf3iqORwww9rx2AY6pgFVh2wAuBQ1yYjkQL6hyf8vc4bUut2b0LNiYvt8RSD52RoX12RppQCu%2BZwAt5F6GSut57QO6WTxmqDZnejRgkzMc1HLUnCq7tAabrBgImqx8byfP6WBKmi0pQaSA5tkfPHSuMRRvYnuQ1Xd%2FTtg%2BVtX3FeSNS26T9QQCNThUVsp2qRPjdnlM3PtNkZKTxkg0Om2riaQ4jWQYCJRfIr0eSqIgmAkPDx8&X-Amz-Signature=19e6b9444c19dfaab257b31d3f00adeb0513a6b6e68e98c89ed3c349681fad01&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=846a55e6e1554733&x-notion-source=api)


![IMG_5019.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fbaaf07e-b836-4861-b202-a74ed548abb8/IMG_5019.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RZTA3FST%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T011015Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGYaCXVzLXdlc3QtMiJGMEQCIDsC8hAkDNoyWB%2FhBVyWqt0kePMwtinERPeGt0gmUS4CAiAq8zHRfIDVa9x39JJXeoRX25i%2FIKXopO9%2Br0j%2BTeMKBir%2FAwgvEAAaDDYzNzQyMzE4MzgwNSIMtzDeERPPLQa2Wt%2BmKtwDMqXGi5H%2BoGWwFzK0UYCEN4tP3m5kCCUoCj713y1tUOCDyIIz8C6gX003ETVOaySNUFmbXWD4hZHSpz5hX%2Bsm0emUSrEnW7IDHj6YllvI7IV9CNZm1mCoskiX1pLt43hUzcMlOrnqbTnipa0SPn4JnuWCNW2GA6BcxazXiU0L9qcF7U2rBkaYVvrbFH8LF7g3f30xGnMLqpqWAtX%2B%2BO9x05Irq%2Fm4amY0DCUg9zRb%2FF9n7y2eVMZBECcXIgD5of%2BxqcOJP1PTS2hbl10nQOjm%2FS5Tj8BgNVr7yKWJ%2F6%2BZqzhpaZya4dKLb%2FHx1Lesx6YlL9hvxZyCVjQhqdUSF4%2Be2dVqetVEnh67NVH87XNAZhttLPjfCbbKVOBlouNOxXApN35NZdZxxxTzoKiigYWanfC05bGN0gY5MVB%2FzgSBbfrGhVzy4ycAIwhGsGor1t5my%2B7ZNVOP2vAYHJ%2BrwaxERV4dXMKwpwgf9moeUwo2xRppMZOFk5dih3y68lZWteYtbG8QyV5%2FmP9OXG4C4ooiWC90xW0xmFJtJYUYtoM9DWjFEqP%2BtNVXpxmmqR1eww35JuZWS49Rxcd2oJLCGee8ZSIm4JPVkQsmBz7geI6aK2Ln%2BCfhxwaXf3iqORwww9rx2AY6pgFVh2wAuBQ1yYjkQL6hyf8vc4bUut2b0LNiYvt8RSD52RoX12RppQCu%2BZwAt5F6GSut57QO6WTxmqDZnejRgkzMc1HLUnCq7tAabrBgImqx8byfP6WBKmi0pQaSA5tkfPHSuMRRvYnuQ1Xd%2FTtg%2BVtX3FeSNS26T9QQCNThUVsp2qRPjdnlM3PtNkZKTxkg0Om2riaQ4jWQYCJRfIr0eSqIgmAkPDx8&X-Amz-Signature=1b8ce628635865fed3d6edf5b72ac06e98d78f8a7f48c424cb1be69ef9768e15&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=7dbb3526286229dd&x-notion-source=api)


![43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/800820a1-f0c0-432c-bc83-8a0f01a31eb4/43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RZTA3FST%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T011015Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGYaCXVzLXdlc3QtMiJGMEQCIDsC8hAkDNoyWB%2FhBVyWqt0kePMwtinERPeGt0gmUS4CAiAq8zHRfIDVa9x39JJXeoRX25i%2FIKXopO9%2Br0j%2BTeMKBir%2FAwgvEAAaDDYzNzQyMzE4MzgwNSIMtzDeERPPLQa2Wt%2BmKtwDMqXGi5H%2BoGWwFzK0UYCEN4tP3m5kCCUoCj713y1tUOCDyIIz8C6gX003ETVOaySNUFmbXWD4hZHSpz5hX%2Bsm0emUSrEnW7IDHj6YllvI7IV9CNZm1mCoskiX1pLt43hUzcMlOrnqbTnipa0SPn4JnuWCNW2GA6BcxazXiU0L9qcF7U2rBkaYVvrbFH8LF7g3f30xGnMLqpqWAtX%2B%2BO9x05Irq%2Fm4amY0DCUg9zRb%2FF9n7y2eVMZBECcXIgD5of%2BxqcOJP1PTS2hbl10nQOjm%2FS5Tj8BgNVr7yKWJ%2F6%2BZqzhpaZya4dKLb%2FHx1Lesx6YlL9hvxZyCVjQhqdUSF4%2Be2dVqetVEnh67NVH87XNAZhttLPjfCbbKVOBlouNOxXApN35NZdZxxxTzoKiigYWanfC05bGN0gY5MVB%2FzgSBbfrGhVzy4ycAIwhGsGor1t5my%2B7ZNVOP2vAYHJ%2BrwaxERV4dXMKwpwgf9moeUwo2xRppMZOFk5dih3y68lZWteYtbG8QyV5%2FmP9OXG4C4ooiWC90xW0xmFJtJYUYtoM9DWjFEqP%2BtNVXpxmmqR1eww35JuZWS49Rxcd2oJLCGee8ZSIm4JPVkQsmBz7geI6aK2Ln%2BCfhxwaXf3iqORwww9rx2AY6pgFVh2wAuBQ1yYjkQL6hyf8vc4bUut2b0LNiYvt8RSD52RoX12RppQCu%2BZwAt5F6GSut57QO6WTxmqDZnejRgkzMc1HLUnCq7tAabrBgImqx8byfP6WBKmi0pQaSA5tkfPHSuMRRvYnuQ1Xd%2FTtg%2BVtX3FeSNS26T9QQCNThUVsp2qRPjdnlM3PtNkZKTxkg0Om2riaQ4jWQYCJRfIr0eSqIgmAkPDx8&X-Amz-Signature=80992f3c0ac8e22fb94e60ab61ce4fa8130eb30215ac176a8c0e47117254fa77&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=87578cf9c108520b&x-notion-source=api)


</details>

<details>
<summary>[Subset Sum Problem ](https://www.geeksforgeeks.org/problems/subset-sum-problem-1611555638/1)- Given an array, return true if a subset exists whose total is equal to target S</summary>
- How is this same as 0/1 Knapsack?  We are trying to include/exclude such that the sum adds up to W as in 0/1 knapsack

![Him_in_hon.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/69a1c905-9003-4298-b76e-e9be5f918415/Him_in_hon.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666JHGPZTW%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T011015Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGYaCXVzLXdlc3QtMiJGMEQCIAU4pIoV9%2BwsijMJGgW1EzAoTgRnWGP7MocGoasgVnxuAiAOZcSjld0PobN%2B0ea7nENL9ck32R9i9IZ06S2DVwRqtSr%2FAwguEAAaDDYzNzQyMzE4MzgwNSIMIvSnIliaB5sQI2eAKtwDn7H2aoGQLyhnweq2gk8JBTmKeudJ7FyT6XigwiaOslENjh3XRg%2BcRu5ftZqdmHOacZamIx%2FrjDGH4t1JnW2cetxLb00nMsBktRW9h8C9lsq2UVvRozzM8vhBP5wcK9aHiOi4Powt8FWLKGpqR%2Bx1ZVnUg5bF7riSrhv2mqOejiSVbIL3WGzEZdKMeXP2NGn%2BG3MXRiuVfE7Rt0SOsEmVdqszq6i12U63go0Z2XdTwsg4hwlcGTXMge1NLQlrxRXry6cixv6GCIfkOAvz%2Bkor6GTSQzyAzYTVYyCJvWBjfrmeou91ALoNHADwsD7TqxXAWMDYwwXF1BOYKOibzWKQfvzF1G3kBFXgsLY20FygeeA4R0uDuwPkiDT02%2Fkror42iFZKOMCu62KtkUSiS0%2ByzeaJpV7iLOmmg8Q4Z4zus8Su1xnooJsZVqPcpEH6s%2BxQp1FkLFz%2FafgtBmU0Jh%2F7Sx4lFYijCEfDJS%2B3PDKJHn5H3aZIzbHsSzqrURILtdSSWizgsqSKnp1wCRXg2JQs2Vj9ksApJxEk1W6KAvdhjTehJBeVxGYjA6it57dCRaW4z97%2B3oBZ8aPhKmyHeiOozp91rauGIrGk9Mv4AHe27U%2BsGtMfYUG8gbRW9nYw%2Bdfx2AY6pgEiwBuKPiOuq07snlEquJmDenRhrbebLG9Y5GiW7NiFkr5Z%2FBZxW96lHtveSjGUyrurZH6sIkJAbINs3gbxC%2FA3XWnyPR9HobMOpBFwOqjgxoGxFZPA38%2BuR53DtGaLd9oLt5zsPXjFaKWNFVVk4d%2BgVF1rSrjbUbS%2BlwoySB5UAVxjaBKS%2FjTR0zwxx9mfB5X2GRmMBmfpQEvNcYNRHASEZw0Zx7ml&X-Amz-Signature=e3843cdbb5f4f5ed87ad38fc91d04235505df813667355b26cc7b383e7fa5c74&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=9eeed542880854b9&x-notion-source=api)


![Sp_2_-_This_antil_the_matrix.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/dcaa4dc5-a991-44bb-b59e-488af2f5ba03/Sp_2_-_This_antil_the_matrix.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666FU4EODO%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T011016Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGYaCXVzLXdlc3QtMiJGMEQCIH4SjgWxjWSPPDRosOAA9TPQmT%2FZqxqdBuAM6nKmSiJIAiB121zi5zSYC%2F3d8PAhk5J%2B4FcAG34SltrIaJkoIQtM9Cr%2FAwguEAAaDDYzNzQyMzE4MzgwNSIMKjNltWKVuU9cx8akKtwDuHE1VSeoh6zG0IVDtQtek06UBBUqtA8%2B0X57qdRBfjsbyYYQFw41FiSqzQDTZgToo4fLbNKHGykhylnISbStbgEVKf3OIEI%2F6Wu8hAbvU0cdQFzN%2BzFNoCwQZUQTNdcaDpnVUbk2X9RKlvhWM7VaiixN3bshVd7Rxdwx7FRN1DrsUJ%2F%2FnY7McRGifRwaQ%2By00fxbdO93IjrkSqIKQoB3Z7WUb7XHBvfqhymwbIWu%2F%2F29dZg1AMrq7UMVlJl5QE8hWW9rZkDTKPg6G0wDDejna6SdhngXmMjWZcK9R8ulm5GfqQhXhWYvtQzbtPhM%2BwgkKpkCKffVbSV051wwCalHXVGi0dQa1Mej4zPRSxoTvYiptfYnjrWvJ%2B%2BIOq4AVYCFpZ1wGUiszWnFr4p9ipbZARXNXyM3AXe9PiHskFp2hRQmXLGKBqGWM5kTyF8tksxyyxGhlm2X8sD75BNZPGXUGISgzKu2Q7f8L7t3595etjqC7Ii5R%2B1HFSR4uv5hvwe1CCmbo%2FCtnK6fw0VXszEiyvcFblzD9nlYHpmKoG7wKcSCZh3fnQaeMYdn2wY3lmy9asH25H7bAzXEvDZVOBO9tcj4qx7%2F3yHGakwBmiVmvEcmjogAKl8Pd8gfxbgwgtjx2AY6pgGkIXXNTdNY7Hu9BSTlo68ZqJrhjh4GuVHiBWjzlBSdEnUAaK41VPRE42Ac7O0OWUayDoGFV%2Bg8kHbwSB%2FWxhrPtlrm9C2haiD1lBPojh82pJgcUcXpDx6%2FowLw1oqeMMsQrkTpL5B8prv5MTgN%2BFwe5TlIXj0lBUqeTNPQoLYheTCGcleyRvZLgJxANYGiqXHF4W3NqU0fuu9VEeKL7RfxXOAWuutI&X-Amz-Signature=33f7f7c59fa6db5649208fbf4ed9d619b279214bde4d23ab62a4f903bfc01555&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=504783d810a79dc0&x-notion-source=api)


![IMG_5023.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/09ac20c0-ad69-4872-b088-54dbf4149c88/IMG_5023.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666FU4EODO%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T011016Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGYaCXVzLXdlc3QtMiJGMEQCIH4SjgWxjWSPPDRosOAA9TPQmT%2FZqxqdBuAM6nKmSiJIAiB121zi5zSYC%2F3d8PAhk5J%2B4FcAG34SltrIaJkoIQtM9Cr%2FAwguEAAaDDYzNzQyMzE4MzgwNSIMKjNltWKVuU9cx8akKtwDuHE1VSeoh6zG0IVDtQtek06UBBUqtA8%2B0X57qdRBfjsbyYYQFw41FiSqzQDTZgToo4fLbNKHGykhylnISbStbgEVKf3OIEI%2F6Wu8hAbvU0cdQFzN%2BzFNoCwQZUQTNdcaDpnVUbk2X9RKlvhWM7VaiixN3bshVd7Rxdwx7FRN1DrsUJ%2F%2FnY7McRGifRwaQ%2By00fxbdO93IjrkSqIKQoB3Z7WUb7XHBvfqhymwbIWu%2F%2F29dZg1AMrq7UMVlJl5QE8hWW9rZkDTKPg6G0wDDejna6SdhngXmMjWZcK9R8ulm5GfqQhXhWYvtQzbtPhM%2BwgkKpkCKffVbSV051wwCalHXVGi0dQa1Mej4zPRSxoTvYiptfYnjrWvJ%2B%2BIOq4AVYCFpZ1wGUiszWnFr4p9ipbZARXNXyM3AXe9PiHskFp2hRQmXLGKBqGWM5kTyF8tksxyyxGhlm2X8sD75BNZPGXUGISgzKu2Q7f8L7t3595etjqC7Ii5R%2B1HFSR4uv5hvwe1CCmbo%2FCtnK6fw0VXszEiyvcFblzD9nlYHpmKoG7wKcSCZh3fnQaeMYdn2wY3lmy9asH25H7bAzXEvDZVOBO9tcj4qx7%2F3yHGakwBmiVmvEcmjogAKl8Pd8gfxbgwgtjx2AY6pgGkIXXNTdNY7Hu9BSTlo68ZqJrhjh4GuVHiBWjzlBSdEnUAaK41VPRE42Ac7O0OWUayDoGFV%2Bg8kHbwSB%2FWxhrPtlrm9C2haiD1lBPojh82pJgcUcXpDx6%2FowLw1oqeMMsQrkTpL5B8prv5MTgN%2BFwe5TlIXj0lBUqeTNPQoLYheTCGcleyRvZLgJxANYGiqXHF4W3NqU0fuu9VEeKL7RfxXOAWuutI&X-Amz-Signature=2fc56bbc360e74e7cfa9471f615015270a158122b0b3f3fca95cf1f644c5d977&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a207a704ec29ada3&x-notion-source=api)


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
