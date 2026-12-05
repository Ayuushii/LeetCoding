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

![New_Note.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fc30da06-f738-4c2c-a16f-77a084f018eb/New_Note.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VECRMUXZ%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T164919Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEM%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCWJi0BzwSJ4FMSNYk5KQZTMY5pOwvB7tYTwtGTZxvohwIgUKOTkJ1b7vkqsZ5jddEoaIOw18CX0%2FtLVuuw5dSaQgQqiAQIl%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDE5oqNsJL4vOGul5HCrcAzP16OmqYFn5KhL%2FvZknCGVXb1vx8vGyCVICXPDvYp7dqMxsSHZbrN%2FXptI9ZMxtwt8en3%2BBQTxQ1JbUgSzinZUs46sBupWfr0h9FOsWLIk%2BCli5lHGAt7bY6A8ya5W2Ru8QqlzWuK8f%2BY73xKsoJ4GMBQ1BGQMxynxfpYGmG5DzAhGwMJBwJ2KFb5Fbad0ZCw7gMqgNlo8HJZBGyBVhvQNN9bnN9YEgizyKbpOId42wjZYc9CMbF%2F9bHxmi3RZdZiC9DP1RZht%2Flq0hocJLNjiVCDDKCBmOr9aFD8QZVhcr3Ep95cWtvsMy0ov6QbBG3j5Wg7AisWoTt4GbOvpetWYWAhP4FrmSzU%2FEZUwiB9q6xLGxRX8s6yKSPQHW0VRgeBy%2Bu53acAcu6XzZHARkUhhjfObZkJT%2Fn4bXvukELAbVaf4HMb7VhD1T0mRQiaVuRJMqP3UAE0wj1wogRgDS9xuem9xobi%2F9NvhXMvT87GpEK4MekGwbPMxMNXkOpyJ%2BhmNf25OQW0xIxnGVyQEXdF79ze2s3H2h1fE9pHct50D80QBWjPimaLX9Y1Ej0e0jkFz9DhmRMQCz5i2oC7ML6rf4JisV3aWfl4zFSH3kooXmHt6UZo8ZtgPYePZqMJ%2FN0NgGOqUBqsyMrt1MBPSlA9DSXu6FpRf%2FnSyode8y9qCTVlPBO1IZQFPWtgw%2B%2FvcYjh6tntaMdoCdOYtTf1PqtuaRdoSiPsmxKajbTHD%2FNdM1J9NSdEpeCafoUgW14VTO71xfPbiq9PL7VV1Z53stXSbHsK4tTEXN4XMeUg6WD34RhEFiXXqut1HTervdWylsDm3t9AUc21iLgt%2BqHVZT6gw3ghgp9b6bcSrR&X-Amz-Signature=783857f636da20c342a209b12483cb494b9cd9b7ddfa7bbdc9dd3be8802f289d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5016.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/10332961-23e6-45c8-ac92-2ca0f365732b/IMG_5016.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VECRMUXZ%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T164919Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEM%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCWJi0BzwSJ4FMSNYk5KQZTMY5pOwvB7tYTwtGTZxvohwIgUKOTkJ1b7vkqsZ5jddEoaIOw18CX0%2FtLVuuw5dSaQgQqiAQIl%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDE5oqNsJL4vOGul5HCrcAzP16OmqYFn5KhL%2FvZknCGVXb1vx8vGyCVICXPDvYp7dqMxsSHZbrN%2FXptI9ZMxtwt8en3%2BBQTxQ1JbUgSzinZUs46sBupWfr0h9FOsWLIk%2BCli5lHGAt7bY6A8ya5W2Ru8QqlzWuK8f%2BY73xKsoJ4GMBQ1BGQMxynxfpYGmG5DzAhGwMJBwJ2KFb5Fbad0ZCw7gMqgNlo8HJZBGyBVhvQNN9bnN9YEgizyKbpOId42wjZYc9CMbF%2F9bHxmi3RZdZiC9DP1RZht%2Flq0hocJLNjiVCDDKCBmOr9aFD8QZVhcr3Ep95cWtvsMy0ov6QbBG3j5Wg7AisWoTt4GbOvpetWYWAhP4FrmSzU%2FEZUwiB9q6xLGxRX8s6yKSPQHW0VRgeBy%2Bu53acAcu6XzZHARkUhhjfObZkJT%2Fn4bXvukELAbVaf4HMb7VhD1T0mRQiaVuRJMqP3UAE0wj1wogRgDS9xuem9xobi%2F9NvhXMvT87GpEK4MekGwbPMxMNXkOpyJ%2BhmNf25OQW0xIxnGVyQEXdF79ze2s3H2h1fE9pHct50D80QBWjPimaLX9Y1Ej0e0jkFz9DhmRMQCz5i2oC7ML6rf4JisV3aWfl4zFSH3kooXmHt6UZo8ZtgPYePZqMJ%2FN0NgGOqUBqsyMrt1MBPSlA9DSXu6FpRf%2FnSyode8y9qCTVlPBO1IZQFPWtgw%2B%2FvcYjh6tntaMdoCdOYtTf1PqtuaRdoSiPsmxKajbTHD%2FNdM1J9NSdEpeCafoUgW14VTO71xfPbiq9PL7VV1Z53stXSbHsK4tTEXN4XMeUg6WD34RhEFiXXqut1HTervdWylsDm3t9AUc21iLgt%2BqHVZT6gw3ghgp9b6bcSrR&X-Amz-Signature=fec742893de2c4ad7f65cd082a7b05ca5033ff0af62969695e89468fa08ddf86&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5018.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/71d60d4b-b1fd-4980-ad3c-eb689eca2606/IMG_5018.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VECRMUXZ%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T164919Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEM%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCWJi0BzwSJ4FMSNYk5KQZTMY5pOwvB7tYTwtGTZxvohwIgUKOTkJ1b7vkqsZ5jddEoaIOw18CX0%2FtLVuuw5dSaQgQqiAQIl%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDE5oqNsJL4vOGul5HCrcAzP16OmqYFn5KhL%2FvZknCGVXb1vx8vGyCVICXPDvYp7dqMxsSHZbrN%2FXptI9ZMxtwt8en3%2BBQTxQ1JbUgSzinZUs46sBupWfr0h9FOsWLIk%2BCli5lHGAt7bY6A8ya5W2Ru8QqlzWuK8f%2BY73xKsoJ4GMBQ1BGQMxynxfpYGmG5DzAhGwMJBwJ2KFb5Fbad0ZCw7gMqgNlo8HJZBGyBVhvQNN9bnN9YEgizyKbpOId42wjZYc9CMbF%2F9bHxmi3RZdZiC9DP1RZht%2Flq0hocJLNjiVCDDKCBmOr9aFD8QZVhcr3Ep95cWtvsMy0ov6QbBG3j5Wg7AisWoTt4GbOvpetWYWAhP4FrmSzU%2FEZUwiB9q6xLGxRX8s6yKSPQHW0VRgeBy%2Bu53acAcu6XzZHARkUhhjfObZkJT%2Fn4bXvukELAbVaf4HMb7VhD1T0mRQiaVuRJMqP3UAE0wj1wogRgDS9xuem9xobi%2F9NvhXMvT87GpEK4MekGwbPMxMNXkOpyJ%2BhmNf25OQW0xIxnGVyQEXdF79ze2s3H2h1fE9pHct50D80QBWjPimaLX9Y1Ej0e0jkFz9DhmRMQCz5i2oC7ML6rf4JisV3aWfl4zFSH3kooXmHt6UZo8ZtgPYePZqMJ%2FN0NgGOqUBqsyMrt1MBPSlA9DSXu6FpRf%2FnSyode8y9qCTVlPBO1IZQFPWtgw%2B%2FvcYjh6tntaMdoCdOYtTf1PqtuaRdoSiPsmxKajbTHD%2FNdM1J9NSdEpeCafoUgW14VTO71xfPbiq9PL7VV1Z53stXSbHsK4tTEXN4XMeUg6WD34RhEFiXXqut1HTervdWylsDm3t9AUc21iLgt%2BqHVZT6gw3ghgp9b6bcSrR&X-Amz-Signature=1afa9b18e9cb70b19a66cea55cfd549024d259d1689d5e5d151a9f60f615033e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![e0b602d1-e284-4d12-9f97-9c0da6b269fd.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/04534d47-52bd-41da-b25a-3ee7ec40f969/e0b602d1-e284-4d12-9f97-9c0da6b269fd.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WUEAPVRQ%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T164920Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEM%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIFTRitiqllIbLkpxu375FkdJVeU%2F%2F3CPm9n10zpx31C5AiEAkG2%2F7Qc7Yzj5HIGzb949GmJIgKOEfMOpxzSc3w3MzPQqiAQIl%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDCYfFRSjaeFQm7T8hircAxAnX2hfqR9KX1TUE8GtXkwOrzIqW%2BrpY2jrwXwcln0dzyDwXHSkXja2g7Jdf%2FoSwQJydNeCEEqCmffdo5DlNeFQpeNYx4SgPBsQST77mmj4Ja%2BiRuDhfdTNmKuEb%2F0XZLShtjdDq5t1bkCd7ryYFZZSTBaZA%2F9gHBPpTvd63hbnkIC7V78ztyyCDupnGWodwHHLpUcuJnqqVX57iqlAZj792tesZowcjZNZSFCnfO5ejDyfi76Sv%2BG1h8YhIMz%2FdjlVS7ABDYLx8U%2FbDF2LTSk3Wx%2B%2FLgAz5dGzE585g%2BBBoHpq%2B62Gr5lo9p0qImU%2Bo1Yjxmk3EHRXLXFAgGsak4YaMvZkdgWVXlV9Boc71ImzoZssHcqP2s4utnoIMfTPKgcjoTq0IN8iWftlzPxqp5UMCa6ORWjhcT1SrlbvBpRFc6jG4Pg3mf4c5zAEQnY2GUEpVG02cRvMIiiOvxpISjrj2wlaRqfBWNBK3g1HEpjlP3Vmg6z4OERzLHhFlqbXfvn2DFVSYlrP7bbkTTv65MhVR%2FzRKn9tcoDX%2Bs8Ehtl1yVxJT%2FKyyggstKaJWh%2BP83jYsmH5CpxHtKSElUE9%2FkafWv14BqvcyFLyspGrE%2BsV%2BLPgJ6eHWOnKzU4yMLTO0NgGOqUBASn4t%2BqMAiqM2RoudWlu08aH9bfBEepekmrdZ6mWsFYoG6nfJJmvbAXcLGhaVDiMdzkkjQ8YH6wwxnLjLPxcoA8fKQXExOva8zwlfvoC0IQiyPpCnsTwcBQ1nv3tXJPNvFmi1%2Fkm1NPnhn%2F5SVInniXfleM40jtfjQGTJ0XOjtlmlkDE43kG0CfI%2BexKDuuTac6r%2By5dO84P8UafKaaJvhlKUwVL&X-Amz-Signature=8c76195496858f9f479d8df7fc940970d48012ea1a3f1171d3f2182fbece6e43&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5017.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/d394bc01-d8d5-4fb8-9a76-ab7046fd24f6/IMG_5017.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WUEAPVRQ%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T164920Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEM%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIFTRitiqllIbLkpxu375FkdJVeU%2F%2F3CPm9n10zpx31C5AiEAkG2%2F7Qc7Yzj5HIGzb949GmJIgKOEfMOpxzSc3w3MzPQqiAQIl%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDCYfFRSjaeFQm7T8hircAxAnX2hfqR9KX1TUE8GtXkwOrzIqW%2BrpY2jrwXwcln0dzyDwXHSkXja2g7Jdf%2FoSwQJydNeCEEqCmffdo5DlNeFQpeNYx4SgPBsQST77mmj4Ja%2BiRuDhfdTNmKuEb%2F0XZLShtjdDq5t1bkCd7ryYFZZSTBaZA%2F9gHBPpTvd63hbnkIC7V78ztyyCDupnGWodwHHLpUcuJnqqVX57iqlAZj792tesZowcjZNZSFCnfO5ejDyfi76Sv%2BG1h8YhIMz%2FdjlVS7ABDYLx8U%2FbDF2LTSk3Wx%2B%2FLgAz5dGzE585g%2BBBoHpq%2B62Gr5lo9p0qImU%2Bo1Yjxmk3EHRXLXFAgGsak4YaMvZkdgWVXlV9Boc71ImzoZssHcqP2s4utnoIMfTPKgcjoTq0IN8iWftlzPxqp5UMCa6ORWjhcT1SrlbvBpRFc6jG4Pg3mf4c5zAEQnY2GUEpVG02cRvMIiiOvxpISjrj2wlaRqfBWNBK3g1HEpjlP3Vmg6z4OERzLHhFlqbXfvn2DFVSYlrP7bbkTTv65MhVR%2FzRKn9tcoDX%2Bs8Ehtl1yVxJT%2FKyyggstKaJWh%2BP83jYsmH5CpxHtKSElUE9%2FkafWv14BqvcyFLyspGrE%2BsV%2BLPgJ6eHWOnKzU4yMLTO0NgGOqUBASn4t%2BqMAiqM2RoudWlu08aH9bfBEepekmrdZ6mWsFYoG6nfJJmvbAXcLGhaVDiMdzkkjQ8YH6wwxnLjLPxcoA8fKQXExOva8zwlfvoC0IQiyPpCnsTwcBQ1nv3tXJPNvFmi1%2Fkm1NPnhn%2F5SVInniXfleM40jtfjQGTJ0XOjtlmlkDE43kG0CfI%2BexKDuuTac6r%2By5dO84P8UafKaaJvhlKUwVL&X-Amz-Signature=b8f001c8d473b5014866c15be7f95179de8429b5c3fd1fbbc3f0c6046ac37de6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5019.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fbaaf07e-b836-4861-b202-a74ed548abb8/IMG_5019.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WUEAPVRQ%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T164920Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEM%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIFTRitiqllIbLkpxu375FkdJVeU%2F%2F3CPm9n10zpx31C5AiEAkG2%2F7Qc7Yzj5HIGzb949GmJIgKOEfMOpxzSc3w3MzPQqiAQIl%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDCYfFRSjaeFQm7T8hircAxAnX2hfqR9KX1TUE8GtXkwOrzIqW%2BrpY2jrwXwcln0dzyDwXHSkXja2g7Jdf%2FoSwQJydNeCEEqCmffdo5DlNeFQpeNYx4SgPBsQST77mmj4Ja%2BiRuDhfdTNmKuEb%2F0XZLShtjdDq5t1bkCd7ryYFZZSTBaZA%2F9gHBPpTvd63hbnkIC7V78ztyyCDupnGWodwHHLpUcuJnqqVX57iqlAZj792tesZowcjZNZSFCnfO5ejDyfi76Sv%2BG1h8YhIMz%2FdjlVS7ABDYLx8U%2FbDF2LTSk3Wx%2B%2FLgAz5dGzE585g%2BBBoHpq%2B62Gr5lo9p0qImU%2Bo1Yjxmk3EHRXLXFAgGsak4YaMvZkdgWVXlV9Boc71ImzoZssHcqP2s4utnoIMfTPKgcjoTq0IN8iWftlzPxqp5UMCa6ORWjhcT1SrlbvBpRFc6jG4Pg3mf4c5zAEQnY2GUEpVG02cRvMIiiOvxpISjrj2wlaRqfBWNBK3g1HEpjlP3Vmg6z4OERzLHhFlqbXfvn2DFVSYlrP7bbkTTv65MhVR%2FzRKn9tcoDX%2Bs8Ehtl1yVxJT%2FKyyggstKaJWh%2BP83jYsmH5CpxHtKSElUE9%2FkafWv14BqvcyFLyspGrE%2BsV%2BLPgJ6eHWOnKzU4yMLTO0NgGOqUBASn4t%2BqMAiqM2RoudWlu08aH9bfBEepekmrdZ6mWsFYoG6nfJJmvbAXcLGhaVDiMdzkkjQ8YH6wwxnLjLPxcoA8fKQXExOva8zwlfvoC0IQiyPpCnsTwcBQ1nv3tXJPNvFmi1%2Fkm1NPnhn%2F5SVInniXfleM40jtfjQGTJ0XOjtlmlkDE43kG0CfI%2BexKDuuTac6r%2By5dO84P8UafKaaJvhlKUwVL&X-Amz-Signature=a74cd8d83270037ce5886a71ebe00f8a2eea1fb3784aeddb0c9b11e413884e2e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/800820a1-f0c0-432c-bc83-8a0f01a31eb4/43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WUEAPVRQ%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T164920Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEM%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIFTRitiqllIbLkpxu375FkdJVeU%2F%2F3CPm9n10zpx31C5AiEAkG2%2F7Qc7Yzj5HIGzb949GmJIgKOEfMOpxzSc3w3MzPQqiAQIl%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDCYfFRSjaeFQm7T8hircAxAnX2hfqR9KX1TUE8GtXkwOrzIqW%2BrpY2jrwXwcln0dzyDwXHSkXja2g7Jdf%2FoSwQJydNeCEEqCmffdo5DlNeFQpeNYx4SgPBsQST77mmj4Ja%2BiRuDhfdTNmKuEb%2F0XZLShtjdDq5t1bkCd7ryYFZZSTBaZA%2F9gHBPpTvd63hbnkIC7V78ztyyCDupnGWodwHHLpUcuJnqqVX57iqlAZj792tesZowcjZNZSFCnfO5ejDyfi76Sv%2BG1h8YhIMz%2FdjlVS7ABDYLx8U%2FbDF2LTSk3Wx%2B%2FLgAz5dGzE585g%2BBBoHpq%2B62Gr5lo9p0qImU%2Bo1Yjxmk3EHRXLXFAgGsak4YaMvZkdgWVXlV9Boc71ImzoZssHcqP2s4utnoIMfTPKgcjoTq0IN8iWftlzPxqp5UMCa6ORWjhcT1SrlbvBpRFc6jG4Pg3mf4c5zAEQnY2GUEpVG02cRvMIiiOvxpISjrj2wlaRqfBWNBK3g1HEpjlP3Vmg6z4OERzLHhFlqbXfvn2DFVSYlrP7bbkTTv65MhVR%2FzRKn9tcoDX%2Bs8Ehtl1yVxJT%2FKyyggstKaJWh%2BP83jYsmH5CpxHtKSElUE9%2FkafWv14BqvcyFLyspGrE%2BsV%2BLPgJ6eHWOnKzU4yMLTO0NgGOqUBASn4t%2BqMAiqM2RoudWlu08aH9bfBEepekmrdZ6mWsFYoG6nfJJmvbAXcLGhaVDiMdzkkjQ8YH6wwxnLjLPxcoA8fKQXExOva8zwlfvoC0IQiyPpCnsTwcBQ1nv3tXJPNvFmi1%2Fkm1NPnhn%2F5SVInniXfleM40jtfjQGTJ0XOjtlmlkDE43kG0CfI%2BexKDuuTac6r%2By5dO84P8UafKaaJvhlKUwVL&X-Amz-Signature=52af2ca89eb55d100f41b262b96370ac74185f0d40da79e11f4c7dc4696444cf&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


</details>

<details>
<summary>[Subset Sum Problem ](https://www.geeksforgeeks.org/problems/subset-sum-problem-1611555638/1)- Given an array, return true if a subset exists whose total is equal to target S</summary>
- How is this same as 0/1 Knapsack?  We are trying to include/exclude such that the sum adds up to W as in 0/1 knapsack

![Him_in_hon.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/69a1c905-9003-4298-b76e-e9be5f918415/Him_in_hon.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666UCSYHLA%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T164920Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEM%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQD9RF7z7CKfiql3q9F4MVEsrbKl8qZrZofrOcm2rm0vFgIhAPG9%2BGZ07kYIvYSxjLALiWvDFSuWrEGDla2h1cVxqStWKogECJf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzM7ou2eay6F%2BpfvLUq3AOvGawqNcmOhWbl988%2FWn%2B1w%2B1YC4ywO9TmE1qiaHIc7iouRByUFdJPXD%2Fnb%2FGCIuGtICxdlsJu3ImP5%2F39eznRd2k%2FyFLEbql%2B8VvIG%2BM%2BDZkjtV2NfhCgz5wAuQTDmsAzSw7i8scmdF5OoUQoG6cKcnPEHqbbt8oM2weSdDQKslqHo1MOuGoH4%2F0rSvqYaS1wRKcuBbZZPME0LfcHWcfcaVbnW0jUeZb7d4h8w%2B8NHF%2FmE0oPSPksMIcnx9n2xEVypTVKZ15fEdsmbmqcku48FyNNpmdP0X5z%2FIiyhpptPhmOzSQ3gi7DNvePoIeYtkQpLHNZPajT2LvI8%2BPDWZUDXgMipJeHeYvjvTOOMmLtc9A6pFa86PV6PAfyEbhEgzwiwgGa1%2BIF%2Fni3MFbgLibhL%2FBr58frIZlSlf3kggFKJa71JJXWGvXM%2ByDZWQEoaTS5T4NOiyfp6Yi%2BnRuVPzbz%2BWCidL6LCQQz2WXFpDnnZf70ZhShDjtgtpNnOPGM%2B%2FLXBZ8u3uhuWN7Dl8sS3oEIXD1LOqZWekTo%2BuUoRwD2mlyQhtNi8DzogOVF9WqExf4ce6jzSomb2jH4W94%2BuafzuttFU7gJh4CJdkhWIQhAA7cIVRhJ%2FyvjpvxhyDD4zNDYBjqkAbKonRUQq9%2FnH2kPBINUVAev2H0ob%2Bacex%2B%2BaoWeJeYrNFOi4l14DX1rngPCQsMMX6gDp6dFwPXUqz5DmYsKCLXC%2BPP91nf%2F6MGWPWmhjMDJdkuYpIj%2Bb%2FvuR2jSCRt96%2F5PyJwSFCeMY7OzRKeU348V%2BZyzxwZvLvWUkaXSpVsB%2BWca3TpPYWIpLG2js5dXJNDxDDn%2Bl3kaLzIjhHm3pM2frejB&X-Amz-Signature=15356b5eb23ff90be06579271f58428aa9e527c8f153863e79f0e3b04891d0da&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![Sp_2_-_This_antil_the_matrix.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/dcaa4dc5-a991-44bb-b59e-488af2f5ba03/Sp_2_-_This_antil_the_matrix.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664HXTYLKE%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T164920Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEM%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIF%2B6syRHjizuKEBU0mnGDXUh6IeV39TpYB1e%2B7bcCVMQAiBeLP2JZPxHJ3kVeI2OBqeSTb0ksgNnoXT8jqmkAzjVGCqIBAiX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMOTJE%2FXxy1GF18epYKtwDRu5vRE8m9OOMiPSMm4C6q%2Ft%2BAFONMpwYxtuyn%2FoSHlaJPo3tPxAlCsN3YwzPA6LeBY12dlNj7rNgK%2BPuIZ%2FFC3o%2FmbneNMPk4ndI8jHWm2v9pAez4hOIBUM0ss7Ua%2Fnn3DCiQ0yd69NBRPHViHER7Ww3LDSUduO2o8%2FK1bTN%2BjL%2BSAGjHgaunHh%2Bz0JjhPsgrESTrh7673Rr9OWaVyh0WQeXkAe%2Bj1gZ1GSDMenzRlLBTfkCPBSiCjq9dShZ0pjhOGnX54EQZDeXrEZrdgM3jIPHSAJ3UdABSdNiwwuKRe8IdMWyb51GO4M8je2qMF2BHEHcRqR8p0CIK%2FhMIJIRccoA3lNFoMRr9OVNqVuxvmAXhJK3KGaCISpNDwcg1NDa86F6NrbH5gBhS6Q%2FyytykU%2F6EIkt6toakunZ6c7hTWHBHaxnCQVGEMnVfO1j9Zex7EDEPSOWX%2BkPZxuExXIm7vAJPAVUEno0fQgiZ7DfCaZSuOo%2FyNc8x0tStnMb9DFQLAfZCr9tVKqv5BvIaeHUkjA06FSImYEjbBBnYPiptGndSjDkkXunxDUf%2Fw9INnO3MB6hA7iFseuZnDF%2F63WHqKX1q%2BpNrCXXgCY3%2FiyxtWtr8xcdB%2FgPrugwzTAwusvQ2AY6pgFKGAb1V8vbktnyRyv6lqdsRD%2Fyq%2BcHp6iSyccRpAHORDIEpgyxBbNstDRw9H1AQOstzn7RxYmOpkXN5YWgCwj4LvC%2Fql%2BIz36O6q2%2BZRXI9TXl9%2FsyVhshlQXbSRl3SJye54it8fFlxeHH13RpiUARByTp719ZzEjwnS5aa9PsPfc5BmOZzR9qq1cpE7o%2FYF5cXxzCTV8SBbQCBBnL6f6DGFcHrzuG&X-Amz-Signature=228f677a87815ad7c9f20bfa662c0182172c9dac661eb522d982ba3e542c3b83&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5023.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/09ac20c0-ad69-4872-b088-54dbf4149c88/IMG_5023.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664HXTYLKE%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T164920Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEM%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIF%2B6syRHjizuKEBU0mnGDXUh6IeV39TpYB1e%2B7bcCVMQAiBeLP2JZPxHJ3kVeI2OBqeSTb0ksgNnoXT8jqmkAzjVGCqIBAiX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMOTJE%2FXxy1GF18epYKtwDRu5vRE8m9OOMiPSMm4C6q%2Ft%2BAFONMpwYxtuyn%2FoSHlaJPo3tPxAlCsN3YwzPA6LeBY12dlNj7rNgK%2BPuIZ%2FFC3o%2FmbneNMPk4ndI8jHWm2v9pAez4hOIBUM0ss7Ua%2Fnn3DCiQ0yd69NBRPHViHER7Ww3LDSUduO2o8%2FK1bTN%2BjL%2BSAGjHgaunHh%2Bz0JjhPsgrESTrh7673Rr9OWaVyh0WQeXkAe%2Bj1gZ1GSDMenzRlLBTfkCPBSiCjq9dShZ0pjhOGnX54EQZDeXrEZrdgM3jIPHSAJ3UdABSdNiwwuKRe8IdMWyb51GO4M8je2qMF2BHEHcRqR8p0CIK%2FhMIJIRccoA3lNFoMRr9OVNqVuxvmAXhJK3KGaCISpNDwcg1NDa86F6NrbH5gBhS6Q%2FyytykU%2F6EIkt6toakunZ6c7hTWHBHaxnCQVGEMnVfO1j9Zex7EDEPSOWX%2BkPZxuExXIm7vAJPAVUEno0fQgiZ7DfCaZSuOo%2FyNc8x0tStnMb9DFQLAfZCr9tVKqv5BvIaeHUkjA06FSImYEjbBBnYPiptGndSjDkkXunxDUf%2Fw9INnO3MB6hA7iFseuZnDF%2F63WHqKX1q%2BpNrCXXgCY3%2FiyxtWtr8xcdB%2FgPrugwzTAwusvQ2AY6pgFKGAb1V8vbktnyRyv6lqdsRD%2Fyq%2BcHp6iSyccRpAHORDIEpgyxBbNstDRw9H1AQOstzn7RxYmOpkXN5YWgCwj4LvC%2Fql%2BIz36O6q2%2BZRXI9TXl9%2FsyVhshlQXbSRl3SJye54it8fFlxeHH13RpiUARByTp719ZzEjwnS5aa9PsPfc5BmOZzR9qq1cpE7o%2FYF5cXxzCTV8SBbQCBBnL6f6DGFcHrzuG&X-Amz-Signature=a1750c653cbb77b7202f41dae7c1797ff6fb5f36bf0da26097544a51af92f5bf&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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
