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

![New_Note.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fc30da06-f738-4c2c-a16f-77a084f018eb/New_Note.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WQP5AGBE%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T140453Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDUaCXVzLXdlc3QtMiJGMEQCIArrOf4bWaWoVcVg7ehyGQcolvSh2InUfzZ%2FSCJnM%2B%2FWAiA2ktijMIpF9TKqUIl%2BXNL2wcXTmNSnwRZ5W5deRs4AfCqXBAj9%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMszBYEvTRabpdiKw1KusD956nTvv483i85Tna97iMbw8Na%2F1YwuqCoidCELcQGctIOkEwgYC%2Bm4L%2BtVWyY4RL%2B1sEuXbSAdX5OlvQAjoOroTdw%2BwgIJwfgqbRut%2FIIq98OUxF32cEYfBmjP3DEcuSVhD%2FP0PbiUSCcfANyx6KbDV9kMOntqApEw%2FM3RfFMYaCWeVV78XmuWDonBJ1Av501rthNwjJnr79Z37Q5o0DS30IqSlYvYk%2FfVdIzwJCwMt5GB9tob0oRzVAbAzE1ZQeCcTyvMH%2FSibcmKj9uGfjELiPuUKVV4yy31dio2FfBg83%2BEb2Q77ojZ0Q7isa93sOsH7btKgJoDHvrAZX2bsYz5%2B40MNzSh1GztiT7PmFVXX8u43xYHvS%2FR7etWa1TCQ%2F2%2F5PdqLarYQj2lPJiR9kbuicpKvRMzQRoDV6jQP9EEP4KJWzV85R2SyQpsCiHsayFEQetGBpgQvd5HxZhxmjGGQxyzTfgkqtTcIKTapw%2BJUtWvmkBEFX7Cj8N89fMlykH7FtYD%2FTNF5gzqBu4aYo3KEFF0449gBiBqLONuPHGzuhRz2BX%2BslUIbrUa%2FxeEPZB%2BOA8bCiYI3qL9eNfMupmi1WVnrK6RNTCx59S5yA%2FLq1vlLJGPy7eWOPozoO8b7tfjMeV5y%2F9hz0pgEwhKCf2QY6lwHAxZwJf7OP4ku%2BQPus5LtMycX45Lrxl00bpPPMwMDvaAp%2F1y%2FORDdnbF%2BRU0STF3cPknxCxjiuAUa2Y5xA3BH3TlMByVh8jtgZQ7XKDl1%2Fvou21yj5AndC%2BKaKxAPWODo8iEVmkpgLjSvj6MzPk1ggAdExTbHVX4fS%2FZewkz6wWRTJC%2ByMAAbdDkePFo1l9qFc9%2BW%2BjeH2&X-Amz-Signature=77732bb8af6eeeb48c3e8719b1ba798855554d23310c5efc78fe28aee992d149&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=8ec1302978bc51a3&x-notion-source=api)


![IMG_5016.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/10332961-23e6-45c8-ac92-2ca0f365732b/IMG_5016.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WQP5AGBE%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T140453Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDUaCXVzLXdlc3QtMiJGMEQCIArrOf4bWaWoVcVg7ehyGQcolvSh2InUfzZ%2FSCJnM%2B%2FWAiA2ktijMIpF9TKqUIl%2BXNL2wcXTmNSnwRZ5W5deRs4AfCqXBAj9%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMszBYEvTRabpdiKw1KusD956nTvv483i85Tna97iMbw8Na%2F1YwuqCoidCELcQGctIOkEwgYC%2Bm4L%2BtVWyY4RL%2B1sEuXbSAdX5OlvQAjoOroTdw%2BwgIJwfgqbRut%2FIIq98OUxF32cEYfBmjP3DEcuSVhD%2FP0PbiUSCcfANyx6KbDV9kMOntqApEw%2FM3RfFMYaCWeVV78XmuWDonBJ1Av501rthNwjJnr79Z37Q5o0DS30IqSlYvYk%2FfVdIzwJCwMt5GB9tob0oRzVAbAzE1ZQeCcTyvMH%2FSibcmKj9uGfjELiPuUKVV4yy31dio2FfBg83%2BEb2Q77ojZ0Q7isa93sOsH7btKgJoDHvrAZX2bsYz5%2B40MNzSh1GztiT7PmFVXX8u43xYHvS%2FR7etWa1TCQ%2F2%2F5PdqLarYQj2lPJiR9kbuicpKvRMzQRoDV6jQP9EEP4KJWzV85R2SyQpsCiHsayFEQetGBpgQvd5HxZhxmjGGQxyzTfgkqtTcIKTapw%2BJUtWvmkBEFX7Cj8N89fMlykH7FtYD%2FTNF5gzqBu4aYo3KEFF0449gBiBqLONuPHGzuhRz2BX%2BslUIbrUa%2FxeEPZB%2BOA8bCiYI3qL9eNfMupmi1WVnrK6RNTCx59S5yA%2FLq1vlLJGPy7eWOPozoO8b7tfjMeV5y%2F9hz0pgEwhKCf2QY6lwHAxZwJf7OP4ku%2BQPus5LtMycX45Lrxl00bpPPMwMDvaAp%2F1y%2FORDdnbF%2BRU0STF3cPknxCxjiuAUa2Y5xA3BH3TlMByVh8jtgZQ7XKDl1%2Fvou21yj5AndC%2BKaKxAPWODo8iEVmkpgLjSvj6MzPk1ggAdExTbHVX4fS%2FZewkz6wWRTJC%2ByMAAbdDkePFo1l9qFc9%2BW%2BjeH2&X-Amz-Signature=55a91dd83a0a4bef91b4bc5e17339177a237b56905d2f8c0b8b7b5e8bf321ba9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=99d8112582ff7544&x-notion-source=api)


![IMG_5018.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/71d60d4b-b1fd-4980-ad3c-eb689eca2606/IMG_5018.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WQP5AGBE%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T140453Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDUaCXVzLXdlc3QtMiJGMEQCIArrOf4bWaWoVcVg7ehyGQcolvSh2InUfzZ%2FSCJnM%2B%2FWAiA2ktijMIpF9TKqUIl%2BXNL2wcXTmNSnwRZ5W5deRs4AfCqXBAj9%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMszBYEvTRabpdiKw1KusD956nTvv483i85Tna97iMbw8Na%2F1YwuqCoidCELcQGctIOkEwgYC%2Bm4L%2BtVWyY4RL%2B1sEuXbSAdX5OlvQAjoOroTdw%2BwgIJwfgqbRut%2FIIq98OUxF32cEYfBmjP3DEcuSVhD%2FP0PbiUSCcfANyx6KbDV9kMOntqApEw%2FM3RfFMYaCWeVV78XmuWDonBJ1Av501rthNwjJnr79Z37Q5o0DS30IqSlYvYk%2FfVdIzwJCwMt5GB9tob0oRzVAbAzE1ZQeCcTyvMH%2FSibcmKj9uGfjELiPuUKVV4yy31dio2FfBg83%2BEb2Q77ojZ0Q7isa93sOsH7btKgJoDHvrAZX2bsYz5%2B40MNzSh1GztiT7PmFVXX8u43xYHvS%2FR7etWa1TCQ%2F2%2F5PdqLarYQj2lPJiR9kbuicpKvRMzQRoDV6jQP9EEP4KJWzV85R2SyQpsCiHsayFEQetGBpgQvd5HxZhxmjGGQxyzTfgkqtTcIKTapw%2BJUtWvmkBEFX7Cj8N89fMlykH7FtYD%2FTNF5gzqBu4aYo3KEFF0449gBiBqLONuPHGzuhRz2BX%2BslUIbrUa%2FxeEPZB%2BOA8bCiYI3qL9eNfMupmi1WVnrK6RNTCx59S5yA%2FLq1vlLJGPy7eWOPozoO8b7tfjMeV5y%2F9hz0pgEwhKCf2QY6lwHAxZwJf7OP4ku%2BQPus5LtMycX45Lrxl00bpPPMwMDvaAp%2F1y%2FORDdnbF%2BRU0STF3cPknxCxjiuAUa2Y5xA3BH3TlMByVh8jtgZQ7XKDl1%2Fvou21yj5AndC%2BKaKxAPWODo8iEVmkpgLjSvj6MzPk1ggAdExTbHVX4fS%2FZewkz6wWRTJC%2ByMAAbdDkePFo1l9qFc9%2BW%2BjeH2&X-Amz-Signature=cd10fa8ee8de83bb06202f775842b1be06bdcc9426b9852371cfae6294ec1745&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=793b4ee38ee0dab3&x-notion-source=api)


![e0b602d1-e284-4d12-9f97-9c0da6b269fd.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/04534d47-52bd-41da-b25a-3ee7ec40f969/e0b602d1-e284-4d12-9f97-9c0da6b269fd.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QJMBOBKQ%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T140453Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDUaCXVzLXdlc3QtMiJHMEUCIQD%2B4hNJTdKQ9Rpgd9Oa1h8w3zB9Z5A6s3vm1zl6aCUAjQIgPFGNj%2Fq8sEqIz3bSqwMsIfGckBwamFxiZZ%2FUZRjRBsIqlwQI%2Fv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDDot%2BA9vpgkEJRmzpSrrA%2B7AJVFuXUbLmfXwEfIi4WkQcjRHII2BgaknSJycaq%2FRu2FOg5wg6%2FzIRZx5T%2B0yLyvPIkeca7Moi5gJhAKvM6075KD9BsJkHAexTh6rhYyVBN8jjwBOSr4XW7WDaooNL3zSaOtBTscbVUNT0pnaHqbmMbYg%2FCMrq%2Bepqd5%2Bn%2FHmmw%2F5260MT5gE34DTIAA21ZiDjhgWR3kMvNrDIlynQv0rikgnS%2FdfUEtc7ZteCy5%2B1so%2FHLeL%2F0JH4FFFUnsvwYBrSZUSTJtFIcvrzwsjJS%2BxrhmPPEtZ%2FAOqLsmWBBwsprTI1NfJzNjW%2Bteiqiu2ERE0R6k9jeV%2FiDdHPkrdEu6UogjO408uzCIuaVXSYuvYpWERAH3UsJU62GXEl7ookdHMth9JWPwtmU2Fk7VEExpLVsHt9g2t269BPN%2BfPVSXaW%2FITLK9EApByyrs1aSl2DH3dv29wyMk4sllk%2FNowkA5eplL5xVlEzH9N52YufHRasv0%2F6%2FAHv7kzuRvRDcIf60unAotIoO7MO452%2FmkozlkV%2FdhiONTEvgq4FPHBlAEQ7IKWrnmFnP%2B5TRH7K4k5ZBAAY0JrI0ww%2BWimV5x%2BQtg%2F7djG7Un2o0JEf6C39tTAwhCoiS4NoK7gKcjNoDAqa6mhX0F%2FFJP3a9EMKedn9kGOpYBn46WtOMSArz9Pk8sDaDIokpuB4nOdll6ivGDRCS0l8J%2BTxFJwnfh9b9juN%2Ba3U6PpzIkycgmrY5eGtYorLVw0jIR3jNj34S6wBYgwsUFICrKI0697RPtqanjZ%2FThn2lozU0UY3Yq3VB%2Feyxv2zY26Xh663jvKCok10v8BNre2eD%2FJusOmvb34F4wTCmocmeyzr%2FpKnI%2B&X-Amz-Signature=9849f5949b93df1317c9a44dd4b92fd3056bbcb51346f78811149e77e9036a2e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=92e7eb990f66947f&x-notion-source=api)


![IMG_5017.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/d394bc01-d8d5-4fb8-9a76-ab7046fd24f6/IMG_5017.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QJMBOBKQ%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T140453Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDUaCXVzLXdlc3QtMiJHMEUCIQD%2B4hNJTdKQ9Rpgd9Oa1h8w3zB9Z5A6s3vm1zl6aCUAjQIgPFGNj%2Fq8sEqIz3bSqwMsIfGckBwamFxiZZ%2FUZRjRBsIqlwQI%2Fv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDDot%2BA9vpgkEJRmzpSrrA%2B7AJVFuXUbLmfXwEfIi4WkQcjRHII2BgaknSJycaq%2FRu2FOg5wg6%2FzIRZx5T%2B0yLyvPIkeca7Moi5gJhAKvM6075KD9BsJkHAexTh6rhYyVBN8jjwBOSr4XW7WDaooNL3zSaOtBTscbVUNT0pnaHqbmMbYg%2FCMrq%2Bepqd5%2Bn%2FHmmw%2F5260MT5gE34DTIAA21ZiDjhgWR3kMvNrDIlynQv0rikgnS%2FdfUEtc7ZteCy5%2B1so%2FHLeL%2F0JH4FFFUnsvwYBrSZUSTJtFIcvrzwsjJS%2BxrhmPPEtZ%2FAOqLsmWBBwsprTI1NfJzNjW%2Bteiqiu2ERE0R6k9jeV%2FiDdHPkrdEu6UogjO408uzCIuaVXSYuvYpWERAH3UsJU62GXEl7ookdHMth9JWPwtmU2Fk7VEExpLVsHt9g2t269BPN%2BfPVSXaW%2FITLK9EApByyrs1aSl2DH3dv29wyMk4sllk%2FNowkA5eplL5xVlEzH9N52YufHRasv0%2F6%2FAHv7kzuRvRDcIf60unAotIoO7MO452%2FmkozlkV%2FdhiONTEvgq4FPHBlAEQ7IKWrnmFnP%2B5TRH7K4k5ZBAAY0JrI0ww%2BWimV5x%2BQtg%2F7djG7Un2o0JEf6C39tTAwhCoiS4NoK7gKcjNoDAqa6mhX0F%2FFJP3a9EMKedn9kGOpYBn46WtOMSArz9Pk8sDaDIokpuB4nOdll6ivGDRCS0l8J%2BTxFJwnfh9b9juN%2Ba3U6PpzIkycgmrY5eGtYorLVw0jIR3jNj34S6wBYgwsUFICrKI0697RPtqanjZ%2FThn2lozU0UY3Yq3VB%2Feyxv2zY26Xh663jvKCok10v8BNre2eD%2FJusOmvb34F4wTCmocmeyzr%2FpKnI%2B&X-Amz-Signature=35a551f5617cda4e3df5e0011ba17bd13ddd20d5b2950fc824a79a21737e3e00&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=da7434bc92e9ef44&x-notion-source=api)


![IMG_5019.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fbaaf07e-b836-4861-b202-a74ed548abb8/IMG_5019.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QJMBOBKQ%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T140453Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDUaCXVzLXdlc3QtMiJHMEUCIQD%2B4hNJTdKQ9Rpgd9Oa1h8w3zB9Z5A6s3vm1zl6aCUAjQIgPFGNj%2Fq8sEqIz3bSqwMsIfGckBwamFxiZZ%2FUZRjRBsIqlwQI%2Fv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDDot%2BA9vpgkEJRmzpSrrA%2B7AJVFuXUbLmfXwEfIi4WkQcjRHII2BgaknSJycaq%2FRu2FOg5wg6%2FzIRZx5T%2B0yLyvPIkeca7Moi5gJhAKvM6075KD9BsJkHAexTh6rhYyVBN8jjwBOSr4XW7WDaooNL3zSaOtBTscbVUNT0pnaHqbmMbYg%2FCMrq%2Bepqd5%2Bn%2FHmmw%2F5260MT5gE34DTIAA21ZiDjhgWR3kMvNrDIlynQv0rikgnS%2FdfUEtc7ZteCy5%2B1so%2FHLeL%2F0JH4FFFUnsvwYBrSZUSTJtFIcvrzwsjJS%2BxrhmPPEtZ%2FAOqLsmWBBwsprTI1NfJzNjW%2Bteiqiu2ERE0R6k9jeV%2FiDdHPkrdEu6UogjO408uzCIuaVXSYuvYpWERAH3UsJU62GXEl7ookdHMth9JWPwtmU2Fk7VEExpLVsHt9g2t269BPN%2BfPVSXaW%2FITLK9EApByyrs1aSl2DH3dv29wyMk4sllk%2FNowkA5eplL5xVlEzH9N52YufHRasv0%2F6%2FAHv7kzuRvRDcIf60unAotIoO7MO452%2FmkozlkV%2FdhiONTEvgq4FPHBlAEQ7IKWrnmFnP%2B5TRH7K4k5ZBAAY0JrI0ww%2BWimV5x%2BQtg%2F7djG7Un2o0JEf6C39tTAwhCoiS4NoK7gKcjNoDAqa6mhX0F%2FFJP3a9EMKedn9kGOpYBn46WtOMSArz9Pk8sDaDIokpuB4nOdll6ivGDRCS0l8J%2BTxFJwnfh9b9juN%2Ba3U6PpzIkycgmrY5eGtYorLVw0jIR3jNj34S6wBYgwsUFICrKI0697RPtqanjZ%2FThn2lozU0UY3Yq3VB%2Feyxv2zY26Xh663jvKCok10v8BNre2eD%2FJusOmvb34F4wTCmocmeyzr%2FpKnI%2B&X-Amz-Signature=43ce1a798de7025851f3aa6ce308db5d2bad4255a52f02f6ab760fb869439c88&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4a5ab0bbe2ab7397&x-notion-source=api)


![43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/800820a1-f0c0-432c-bc83-8a0f01a31eb4/43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QJMBOBKQ%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T140453Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDUaCXVzLXdlc3QtMiJHMEUCIQD%2B4hNJTdKQ9Rpgd9Oa1h8w3zB9Z5A6s3vm1zl6aCUAjQIgPFGNj%2Fq8sEqIz3bSqwMsIfGckBwamFxiZZ%2FUZRjRBsIqlwQI%2Fv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDDot%2BA9vpgkEJRmzpSrrA%2B7AJVFuXUbLmfXwEfIi4WkQcjRHII2BgaknSJycaq%2FRu2FOg5wg6%2FzIRZx5T%2B0yLyvPIkeca7Moi5gJhAKvM6075KD9BsJkHAexTh6rhYyVBN8jjwBOSr4XW7WDaooNL3zSaOtBTscbVUNT0pnaHqbmMbYg%2FCMrq%2Bepqd5%2Bn%2FHmmw%2F5260MT5gE34DTIAA21ZiDjhgWR3kMvNrDIlynQv0rikgnS%2FdfUEtc7ZteCy5%2B1so%2FHLeL%2F0JH4FFFUnsvwYBrSZUSTJtFIcvrzwsjJS%2BxrhmPPEtZ%2FAOqLsmWBBwsprTI1NfJzNjW%2Bteiqiu2ERE0R6k9jeV%2FiDdHPkrdEu6UogjO408uzCIuaVXSYuvYpWERAH3UsJU62GXEl7ookdHMth9JWPwtmU2Fk7VEExpLVsHt9g2t269BPN%2BfPVSXaW%2FITLK9EApByyrs1aSl2DH3dv29wyMk4sllk%2FNowkA5eplL5xVlEzH9N52YufHRasv0%2F6%2FAHv7kzuRvRDcIf60unAotIoO7MO452%2FmkozlkV%2FdhiONTEvgq4FPHBlAEQ7IKWrnmFnP%2B5TRH7K4k5ZBAAY0JrI0ww%2BWimV5x%2BQtg%2F7djG7Un2o0JEf6C39tTAwhCoiS4NoK7gKcjNoDAqa6mhX0F%2FFJP3a9EMKedn9kGOpYBn46WtOMSArz9Pk8sDaDIokpuB4nOdll6ivGDRCS0l8J%2BTxFJwnfh9b9juN%2Ba3U6PpzIkycgmrY5eGtYorLVw0jIR3jNj34S6wBYgwsUFICrKI0697RPtqanjZ%2FThn2lozU0UY3Yq3VB%2Feyxv2zY26Xh663jvKCok10v8BNre2eD%2FJusOmvb34F4wTCmocmeyzr%2FpKnI%2B&X-Amz-Signature=43e0d4b88365e8b7ee9a066f6c641eed8d159ebe889d9c7fa5a34a9b29084df0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=976a130cdb48d6b1&x-notion-source=api)


</details>

<details>
<summary>[Subset Sum Problem ](https://www.geeksforgeeks.org/problems/subset-sum-problem-1611555638/1)- Given an array, return true if a subset exists whose total is equal to target S</summary>
- How is this same as 0/1 Knapsack?  We are trying to include/exclude such that the sum adds up to W as in 0/1 knapsack

![Him_in_hon.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/69a1c905-9003-4298-b76e-e9be5f918415/Him_in_hon.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YVD7O6OC%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T140454Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDUaCXVzLXdlc3QtMiJIMEYCIQD3e1KbtYStsb2IFJUysq9IoLLLTDsZUggFltiGIEHp9AIhAInrQQiSYC9%2BGgwvE1hVwGaR42O30g2gBjiuhcKMUESwKpcECP3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwN6ceIB0U%2BYxfoib8q6wP3fGomY9bRyEA7CDbXBpr6IBK01FfH5z4YuZCeJ7nFXeJQhQWN63Bw63Mdkua9jot9nErX0tf9gVyqJyXRq7Xkpq7Dd56FzjtUfrIurzdX8yS9V2uxjBXVW1By8CmSwIYJX%2BIrzj0%2BmRfhb%2FGQQN7E2e2r9f13RBgxa7VRRAmBmaqjcWa14QnaIK1Y1TwR7BQl%2FoUYwN5JcDIUbUMcTt8D9OtdAVDxIEQ0fYQapAa0dwykmqOG89uIRdWD90Ut9ITT4COB9E2%2BLku7zftmb0u6ujaQN2468TvnjNHLCojlVdnpFvB5oZ%2BYGZw7VKsKWMe%2FAV8BxVwpbZWFBYIJ33JsmkA3L9wON4GUhj7AORugk3J6kceoN0JYPG2dxIzvFywdmbKx6y7vabR6Jmc2GcN0W9pHbbix9DiJm03X3FyYzlYcyoLIdSRVltHudr%2F%2Br%2BSH%2FBj3T9ioOWSMZAWwDg9%2Fmj40HRDfxgXtssacu8KdsQV1axH%2FPMaUY6oveK%2BzSbuPZoJqhps3xxlNkBu1dR5anHE497jKqpspbB3vkayQVozRVyuvsfFid1Zx0xoQLXBAY8UksxnqneVWFyifkG5Qmays72ai5n709wqM%2BiSYskodheiFFdSkNyru5n0KSg5NGESbRifLnxbcRjC9n5%2FZBjqVAengAoB%2BfaQUrG%2FAdG%2FeqYZeBtWIpPHcQNsYlfMUe8uWvG2ljp%2B4VIk1R3PQtQDy6pMtgjw8oljdqKYe2H5Q2uPmzZKaR2maeaBl7HooI6J11GOHCJStqE7xzA6voM7vcTpb9MhiHkijSAEyAFraSVi08fGBrVkYtdORxIIGj%2Fa7TZ0xLfALBhxEpiOUA%2F6UUHV2Rl7o&X-Amz-Signature=b9c37dadbcb8ecee05ccb17a9eb4b85cdb4b39255946979469da86115b401b37&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=5468cc6f6720e87e&x-notion-source=api)


![Sp_2_-_This_antil_the_matrix.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/dcaa4dc5-a991-44bb-b59e-488af2f5ba03/Sp_2_-_This_antil_the_matrix.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666TOZLEXA%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T140454Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDUaCXVzLXdlc3QtMiJGMEQCIBqrymySwqWwChztZcPduh%2FI4tebtdCUOglfsRCtjJ2BAiAL1KKzvkrWZIct8sTmfaG%2BhzUR%2FuHcVF5CHykKSf0OQyqXBAj9%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMc5QyyGaEGmpv7YCbKusDw6sd9ZikbUdrMooGVg8yvA8gxXOZXd4%2F3LDpLwiHC6u2XXzzesrS8tFTbli2dfuLr8rTaiOt%2FWCpNudWEkANZp%2FL7AnB5tEto%2BiEXY2oByf3SqmiaDD2gPi8EnVplL9a83v2LDWsZYpULf5uat%2Bue0aCWxYSDMsIpG4xuNN5BfrgKIoIfMvTlMnPce0D4i5KXFi0sr7rHw5S5yPTpfJFKtSf0rZhxDWCM4E5xQ%2BDozJekl3p%2BCGSFTtwJ5MQ4BLxikiOsJ0YlNDXo7sgnEhxYqhsrHjIqpgZ82K4Eas0rWcpIPiA0bEIrejKhIgOn%2Bu5HETrxC%2BT1PH9%2BBOoKEFCd57cE8p5%2F9w7HUjLovp9wZGXyba5QH%2BUhMAUGoOZeQZytNwVcoXC08Ac37PMea9MLsWxjVVdud%2B2ZEIltkcVrcVfyFbcN46SxcCcS9Vwt7b%2FACSdQpyC7dNloOKlZsl%2F2kwkJkppyp2tm1kZZ%2BiSr%2Bw%2FT3gW6tbMxbnibYqABL6lV8A8WRIJuqn83IKMlSXjLxsbRHi7sJyIqeSbikLnc9xa4VxXSFpeQZEIIyJATLi%2BxVweoGTsMScganW3ShgfBrZYg%2F3VJWc8CPFKV3WG3%2FATBqPv12zYRgUUcLbeRMby9ad4vY1Rd5vaSAgwu5%2Bf2QY6lwFqbn%2BcGln2ZzjqbECRx3%2FCy%2BV9RLG6nfxMEEP%2FZAUiA%2FV%2B4IFibo38fVLw%2FdfFJ%2FBj0HzXBXIcuMSaYYY2%2Ff89AinBGlpoJ80GNLeT%2Fx8kyiXk4ZirH5TNj0eUS%2BlS1THjnnHT8FLjhFYVP%2F5TJuzCWmGkq%2BghIq7dZ6bAD%2B%2FdKyTY2SIbqbFVKZ1QQWzB3pqzAZaQg586&X-Amz-Signature=283366d2c9e6cc31311d2734f9c837bf5a4ff55571308992820bd839c847b7a0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=3c0441bbc1a8c815&x-notion-source=api)


![IMG_5023.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/09ac20c0-ad69-4872-b088-54dbf4149c88/IMG_5023.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666TOZLEXA%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T140454Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDUaCXVzLXdlc3QtMiJGMEQCIBqrymySwqWwChztZcPduh%2FI4tebtdCUOglfsRCtjJ2BAiAL1KKzvkrWZIct8sTmfaG%2BhzUR%2FuHcVF5CHykKSf0OQyqXBAj9%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMc5QyyGaEGmpv7YCbKusDw6sd9ZikbUdrMooGVg8yvA8gxXOZXd4%2F3LDpLwiHC6u2XXzzesrS8tFTbli2dfuLr8rTaiOt%2FWCpNudWEkANZp%2FL7AnB5tEto%2BiEXY2oByf3SqmiaDD2gPi8EnVplL9a83v2LDWsZYpULf5uat%2Bue0aCWxYSDMsIpG4xuNN5BfrgKIoIfMvTlMnPce0D4i5KXFi0sr7rHw5S5yPTpfJFKtSf0rZhxDWCM4E5xQ%2BDozJekl3p%2BCGSFTtwJ5MQ4BLxikiOsJ0YlNDXo7sgnEhxYqhsrHjIqpgZ82K4Eas0rWcpIPiA0bEIrejKhIgOn%2Bu5HETrxC%2BT1PH9%2BBOoKEFCd57cE8p5%2F9w7HUjLovp9wZGXyba5QH%2BUhMAUGoOZeQZytNwVcoXC08Ac37PMea9MLsWxjVVdud%2B2ZEIltkcVrcVfyFbcN46SxcCcS9Vwt7b%2FACSdQpyC7dNloOKlZsl%2F2kwkJkppyp2tm1kZZ%2BiSr%2Bw%2FT3gW6tbMxbnibYqABL6lV8A8WRIJuqn83IKMlSXjLxsbRHi7sJyIqeSbikLnc9xa4VxXSFpeQZEIIyJATLi%2BxVweoGTsMScganW3ShgfBrZYg%2F3VJWc8CPFKV3WG3%2FATBqPv12zYRgUUcLbeRMby9ad4vY1Rd5vaSAgwu5%2Bf2QY6lwFqbn%2BcGln2ZzjqbECRx3%2FCy%2BV9RLG6nfxMEEP%2FZAUiA%2FV%2B4IFibo38fVLw%2FdfFJ%2FBj0HzXBXIcuMSaYYY2%2Ff89AinBGlpoJ80GNLeT%2Fx8kyiXk4ZirH5TNj0eUS%2BlS1THjnnHT8FLjhFYVP%2F5TJuzCWmGkq%2BghIq7dZ6bAD%2B%2FdKyTY2SIbqbFVKZ1QQWzB3pqzAZaQg586&X-Amz-Signature=6eb0393a042119a7389cb69ed000fde64c3303a86b7c308f924f192b5edea02c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=f504731dedd8ae92&x-notion-source=api)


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
