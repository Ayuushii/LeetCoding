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

![New_Note.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fc30da06-f738-4c2c-a16f-77a084f018eb/New_Note.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662DLLOQVG%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T183432Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJFMEMCHwxaAaY2OcvuHoQ4w5T8t9pq1h7BcNQ8pGPBDlRb6w8CIBDISZemwJ2L1f9qf%2FhBrkGAPm0mGryWL7E2mVADY26bKpcECL3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzBd%2B1qegtvjWk06pcq6wOUVg45viaPIr9wL1%2B7O7ey8TYffuCgvyH4Kc2PC76I%2F%2BJW8v42eOUlp2shSyrzYo19D5jGygvmO7bTriz940ECKbVZe7dJT%2FGqzuHsnYGOmHOHIRSbnJvTCkoX%2BNPfPJ03AkPmvmbqIsdOPYDuqPAxmkKdY%2BDIEabB7vokIm2X1TQQBlVp6sIngFlWGldylzibIwSYu3JOw0LrVjgkz3buh%2FDa4QEo30q2ZW9AWrAECiLxxW3m2ByP9W39P1GBH6JYmpcGdrmSazDHc2TQX%2Bl6kDhswFlEjhT8%2B6lIZ45R0XyyxYwOs3omu2p45yCr38xGc0grMISX8x6KDFspa%2BLPKs%2F%2FOnDlcGN1mM6frTVuJEn%2FDCbUszduTGUM080PfEsn1TnDLHSrq3sd98hMXgRqdAWNp8OZEW5NXGsCByX8ZBWZHlvGpXJL4HI82P%2FBhBf07V3IwCWZ8KhYPh8anyY7KvZPSW4F68CmSOZJiAlffdjTAVM7OIIOj7bGwhurKHpkYkmSO9u%2F7y7HSgBcGDP7047JXv2BGGOtnjmsOGhEA1EwVlhvjOQvyFOhI2mgDyIK8bbPe%2BFC972cF9PJAs%2BN5hlPOPy9b7tsCROIkId%2Fahk8rZ7BDFjODcC4Om2b9fEkNZY8LKTS1G%2BfADCivMnZBjqYAc5QMLF8GF2dnkND5UNox%2FylJMyYYV5ZRz2ryygiNbbk%2FZ4KL6v1XrlEdsZ7swPKWEawC5eigQ9j62iAeRfBFmG2%2BnRqAsRfcQTe7tip0l%2BhhnaDaj5dKOvthOkpANfaD9isoZAeD%2Bo7lCDZw7GTcwORxtv9n871vMx7EvY34cPNmKmLmaRDap5vfU%2BaqcxPhVNJvKe1JEHX&X-Amz-Signature=823b66c33b8ea8cfc23981af8dbcf8cab5a874752ccb378102e4ae494af1c33a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=64c7bbff43615238&x-notion-source=api)


![IMG_5016.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/10332961-23e6-45c8-ac92-2ca0f365732b/IMG_5016.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662DLLOQVG%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T183432Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJFMEMCHwxaAaY2OcvuHoQ4w5T8t9pq1h7BcNQ8pGPBDlRb6w8CIBDISZemwJ2L1f9qf%2FhBrkGAPm0mGryWL7E2mVADY26bKpcECL3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzBd%2B1qegtvjWk06pcq6wOUVg45viaPIr9wL1%2B7O7ey8TYffuCgvyH4Kc2PC76I%2F%2BJW8v42eOUlp2shSyrzYo19D5jGygvmO7bTriz940ECKbVZe7dJT%2FGqzuHsnYGOmHOHIRSbnJvTCkoX%2BNPfPJ03AkPmvmbqIsdOPYDuqPAxmkKdY%2BDIEabB7vokIm2X1TQQBlVp6sIngFlWGldylzibIwSYu3JOw0LrVjgkz3buh%2FDa4QEo30q2ZW9AWrAECiLxxW3m2ByP9W39P1GBH6JYmpcGdrmSazDHc2TQX%2Bl6kDhswFlEjhT8%2B6lIZ45R0XyyxYwOs3omu2p45yCr38xGc0grMISX8x6KDFspa%2BLPKs%2F%2FOnDlcGN1mM6frTVuJEn%2FDCbUszduTGUM080PfEsn1TnDLHSrq3sd98hMXgRqdAWNp8OZEW5NXGsCByX8ZBWZHlvGpXJL4HI82P%2FBhBf07V3IwCWZ8KhYPh8anyY7KvZPSW4F68CmSOZJiAlffdjTAVM7OIIOj7bGwhurKHpkYkmSO9u%2F7y7HSgBcGDP7047JXv2BGGOtnjmsOGhEA1EwVlhvjOQvyFOhI2mgDyIK8bbPe%2BFC972cF9PJAs%2BN5hlPOPy9b7tsCROIkId%2Fahk8rZ7BDFjODcC4Om2b9fEkNZY8LKTS1G%2BfADCivMnZBjqYAc5QMLF8GF2dnkND5UNox%2FylJMyYYV5ZRz2ryygiNbbk%2FZ4KL6v1XrlEdsZ7swPKWEawC5eigQ9j62iAeRfBFmG2%2BnRqAsRfcQTe7tip0l%2BhhnaDaj5dKOvthOkpANfaD9isoZAeD%2Bo7lCDZw7GTcwORxtv9n871vMx7EvY34cPNmKmLmaRDap5vfU%2BaqcxPhVNJvKe1JEHX&X-Amz-Signature=f212bb29ffbc77d5276a88e5d40f5ff3c1a651ade3cef272b3f66a9216a0f55e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=3dc99ec1177e862b&x-notion-source=api)


![IMG_5018.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/71d60d4b-b1fd-4980-ad3c-eb689eca2606/IMG_5018.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662DLLOQVG%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T183432Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJFMEMCHwxaAaY2OcvuHoQ4w5T8t9pq1h7BcNQ8pGPBDlRb6w8CIBDISZemwJ2L1f9qf%2FhBrkGAPm0mGryWL7E2mVADY26bKpcECL3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzBd%2B1qegtvjWk06pcq6wOUVg45viaPIr9wL1%2B7O7ey8TYffuCgvyH4Kc2PC76I%2F%2BJW8v42eOUlp2shSyrzYo19D5jGygvmO7bTriz940ECKbVZe7dJT%2FGqzuHsnYGOmHOHIRSbnJvTCkoX%2BNPfPJ03AkPmvmbqIsdOPYDuqPAxmkKdY%2BDIEabB7vokIm2X1TQQBlVp6sIngFlWGldylzibIwSYu3JOw0LrVjgkz3buh%2FDa4QEo30q2ZW9AWrAECiLxxW3m2ByP9W39P1GBH6JYmpcGdrmSazDHc2TQX%2Bl6kDhswFlEjhT8%2B6lIZ45R0XyyxYwOs3omu2p45yCr38xGc0grMISX8x6KDFspa%2BLPKs%2F%2FOnDlcGN1mM6frTVuJEn%2FDCbUszduTGUM080PfEsn1TnDLHSrq3sd98hMXgRqdAWNp8OZEW5NXGsCByX8ZBWZHlvGpXJL4HI82P%2FBhBf07V3IwCWZ8KhYPh8anyY7KvZPSW4F68CmSOZJiAlffdjTAVM7OIIOj7bGwhurKHpkYkmSO9u%2F7y7HSgBcGDP7047JXv2BGGOtnjmsOGhEA1EwVlhvjOQvyFOhI2mgDyIK8bbPe%2BFC972cF9PJAs%2BN5hlPOPy9b7tsCROIkId%2Fahk8rZ7BDFjODcC4Om2b9fEkNZY8LKTS1G%2BfADCivMnZBjqYAc5QMLF8GF2dnkND5UNox%2FylJMyYYV5ZRz2ryygiNbbk%2FZ4KL6v1XrlEdsZ7swPKWEawC5eigQ9j62iAeRfBFmG2%2BnRqAsRfcQTe7tip0l%2BhhnaDaj5dKOvthOkpANfaD9isoZAeD%2Bo7lCDZw7GTcwORxtv9n871vMx7EvY34cPNmKmLmaRDap5vfU%2BaqcxPhVNJvKe1JEHX&X-Amz-Signature=323eebcf60888ce6072bf8717e11b7c9c73e8ac975c0699b6a20cb2f4c62b285&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=58ed041293919698&x-notion-source=api)


![e0b602d1-e284-4d12-9f97-9c0da6b269fd.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/04534d47-52bd-41da-b25a-3ee7ec40f969/e0b602d1-e284-4d12-9f97-9c0da6b269fd.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XNWGMB5K%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T183432Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIEU4oub2d48i235o8qgx%2BFZnVMS3hYgOzGXnq9x6k3bSAiEA5nXFjI4LNur9MPisHfY8ACrp%2Fp7qA%2BePU8AqYVPC1xgqlwQIvv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDO6Bktg8bnBIPU91AyrrA6B6J%2BJsvHBKWMOFS3osgjH7slu8gff8YUPS%2BsriIDlXGIHc2teX09nwAsaW5DdREL1RtMs9MoLTZDlsE33fxwdiLYwgYgUSKJK9udzxDANwWpHngKgxAzmPqrVhqeVpBKNMAY4SRudS5OKd2H4oNhj2bX27ZVNhCBS7e2Eq%2BYH%2FEg8ugZv4Jfmi2XkjBxGUtOJZw6cP4H%2BSVIEu3CvI2sMXqe9hCNADTRhNbW1vhauPNqbDSBfBSlXxuCcyWv8VxyqGyzcIcC7YtP3%2FOXK3TDzCciB1crW08rWIq0RcKeIuyZJs7kbbyKa7tvAuqwoyijRJxSb3qtplamY3X8BZ1Zfyug65pvcrlpZwLATTuJpZRm2CUUZj1S6PTqeZ6bPmcVfE0368mjPeavBuAFOc6Y%2FjwhAJgyqM6ry%2FhoVWYg8%2Bpcul%2BpzJrZLIHuaz%2Bn%2FVfs3SnZ4ldTJ36yt%2FOumHLXEeeR4Rl34dFul8PRRYVebKYZIOLDrm6FsmG%2BrvgJvrsnwnnL2T%2F2Vl%2FDaNOG4W%2BPZWZQD884ZjeZsHfXRUUKPARTsG181NJUMemUyTvYT%2BJ59MRTKnGH%2FVEbMs5VUvbMIxogOr3kUrBQuR2yFv%2FDYYKLtRzyeZvyidliouB9rmvAlL7j8V8cpmYhb5MOq%2BydkGOpYBv8%2BgZ60lkqnm0qofBaQl9h%2BKThBiMwQXNQQ%2BUhcH98AdC2YE5UnYTBmOIWhF1lML7oXcC5tpwYEdqph7IMPWJPNZEmUbizKTNHE5cJLXJ152wXazDgHpSBJIuj%2B%2F84gm77xeQNT72ScOcAihpM89MDnVVqwVZWTOah0ICnVFjlCf4NWNf6bkL93X04c11p0xtu%2BdIyIK&X-Amz-Signature=fb2f8086b1e2ba5e65a1e6e74e6a583ded0c92b309826e117cd82f8e656d9b2f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=9a30349784105e68&x-notion-source=api)


![IMG_5017.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/d394bc01-d8d5-4fb8-9a76-ab7046fd24f6/IMG_5017.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XNWGMB5K%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T183432Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIEU4oub2d48i235o8qgx%2BFZnVMS3hYgOzGXnq9x6k3bSAiEA5nXFjI4LNur9MPisHfY8ACrp%2Fp7qA%2BePU8AqYVPC1xgqlwQIvv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDO6Bktg8bnBIPU91AyrrA6B6J%2BJsvHBKWMOFS3osgjH7slu8gff8YUPS%2BsriIDlXGIHc2teX09nwAsaW5DdREL1RtMs9MoLTZDlsE33fxwdiLYwgYgUSKJK9udzxDANwWpHngKgxAzmPqrVhqeVpBKNMAY4SRudS5OKd2H4oNhj2bX27ZVNhCBS7e2Eq%2BYH%2FEg8ugZv4Jfmi2XkjBxGUtOJZw6cP4H%2BSVIEu3CvI2sMXqe9hCNADTRhNbW1vhauPNqbDSBfBSlXxuCcyWv8VxyqGyzcIcC7YtP3%2FOXK3TDzCciB1crW08rWIq0RcKeIuyZJs7kbbyKa7tvAuqwoyijRJxSb3qtplamY3X8BZ1Zfyug65pvcrlpZwLATTuJpZRm2CUUZj1S6PTqeZ6bPmcVfE0368mjPeavBuAFOc6Y%2FjwhAJgyqM6ry%2FhoVWYg8%2Bpcul%2BpzJrZLIHuaz%2Bn%2FVfs3SnZ4ldTJ36yt%2FOumHLXEeeR4Rl34dFul8PRRYVebKYZIOLDrm6FsmG%2BrvgJvrsnwnnL2T%2F2Vl%2FDaNOG4W%2BPZWZQD884ZjeZsHfXRUUKPARTsG181NJUMemUyTvYT%2BJ59MRTKnGH%2FVEbMs5VUvbMIxogOr3kUrBQuR2yFv%2FDYYKLtRzyeZvyidliouB9rmvAlL7j8V8cpmYhb5MOq%2BydkGOpYBv8%2BgZ60lkqnm0qofBaQl9h%2BKThBiMwQXNQQ%2BUhcH98AdC2YE5UnYTBmOIWhF1lML7oXcC5tpwYEdqph7IMPWJPNZEmUbizKTNHE5cJLXJ152wXazDgHpSBJIuj%2B%2F84gm77xeQNT72ScOcAihpM89MDnVVqwVZWTOah0ICnVFjlCf4NWNf6bkL93X04c11p0xtu%2BdIyIK&X-Amz-Signature=198764ce3515f06a92cd4aa5927fa86e4f1cdc26ab8d9b6b91c2f3089d7014e5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=310834d94067a3fe&x-notion-source=api)


![IMG_5019.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fbaaf07e-b836-4861-b202-a74ed548abb8/IMG_5019.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XNWGMB5K%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T183432Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIEU4oub2d48i235o8qgx%2BFZnVMS3hYgOzGXnq9x6k3bSAiEA5nXFjI4LNur9MPisHfY8ACrp%2Fp7qA%2BePU8AqYVPC1xgqlwQIvv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDO6Bktg8bnBIPU91AyrrA6B6J%2BJsvHBKWMOFS3osgjH7slu8gff8YUPS%2BsriIDlXGIHc2teX09nwAsaW5DdREL1RtMs9MoLTZDlsE33fxwdiLYwgYgUSKJK9udzxDANwWpHngKgxAzmPqrVhqeVpBKNMAY4SRudS5OKd2H4oNhj2bX27ZVNhCBS7e2Eq%2BYH%2FEg8ugZv4Jfmi2XkjBxGUtOJZw6cP4H%2BSVIEu3CvI2sMXqe9hCNADTRhNbW1vhauPNqbDSBfBSlXxuCcyWv8VxyqGyzcIcC7YtP3%2FOXK3TDzCciB1crW08rWIq0RcKeIuyZJs7kbbyKa7tvAuqwoyijRJxSb3qtplamY3X8BZ1Zfyug65pvcrlpZwLATTuJpZRm2CUUZj1S6PTqeZ6bPmcVfE0368mjPeavBuAFOc6Y%2FjwhAJgyqM6ry%2FhoVWYg8%2Bpcul%2BpzJrZLIHuaz%2Bn%2FVfs3SnZ4ldTJ36yt%2FOumHLXEeeR4Rl34dFul8PRRYVebKYZIOLDrm6FsmG%2BrvgJvrsnwnnL2T%2F2Vl%2FDaNOG4W%2BPZWZQD884ZjeZsHfXRUUKPARTsG181NJUMemUyTvYT%2BJ59MRTKnGH%2FVEbMs5VUvbMIxogOr3kUrBQuR2yFv%2FDYYKLtRzyeZvyidliouB9rmvAlL7j8V8cpmYhb5MOq%2BydkGOpYBv8%2BgZ60lkqnm0qofBaQl9h%2BKThBiMwQXNQQ%2BUhcH98AdC2YE5UnYTBmOIWhF1lML7oXcC5tpwYEdqph7IMPWJPNZEmUbizKTNHE5cJLXJ152wXazDgHpSBJIuj%2B%2F84gm77xeQNT72ScOcAihpM89MDnVVqwVZWTOah0ICnVFjlCf4NWNf6bkL93X04c11p0xtu%2BdIyIK&X-Amz-Signature=9c880affb73232a5969cd9eb7d9f520815ba9ea319edb1a7433c06d014d4b9be&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=31e2acb44768066b&x-notion-source=api)


![43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/800820a1-f0c0-432c-bc83-8a0f01a31eb4/43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XNWGMB5K%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T183432Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIEU4oub2d48i235o8qgx%2BFZnVMS3hYgOzGXnq9x6k3bSAiEA5nXFjI4LNur9MPisHfY8ACrp%2Fp7qA%2BePU8AqYVPC1xgqlwQIvv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDO6Bktg8bnBIPU91AyrrA6B6J%2BJsvHBKWMOFS3osgjH7slu8gff8YUPS%2BsriIDlXGIHc2teX09nwAsaW5DdREL1RtMs9MoLTZDlsE33fxwdiLYwgYgUSKJK9udzxDANwWpHngKgxAzmPqrVhqeVpBKNMAY4SRudS5OKd2H4oNhj2bX27ZVNhCBS7e2Eq%2BYH%2FEg8ugZv4Jfmi2XkjBxGUtOJZw6cP4H%2BSVIEu3CvI2sMXqe9hCNADTRhNbW1vhauPNqbDSBfBSlXxuCcyWv8VxyqGyzcIcC7YtP3%2FOXK3TDzCciB1crW08rWIq0RcKeIuyZJs7kbbyKa7tvAuqwoyijRJxSb3qtplamY3X8BZ1Zfyug65pvcrlpZwLATTuJpZRm2CUUZj1S6PTqeZ6bPmcVfE0368mjPeavBuAFOc6Y%2FjwhAJgyqM6ry%2FhoVWYg8%2Bpcul%2BpzJrZLIHuaz%2Bn%2FVfs3SnZ4ldTJ36yt%2FOumHLXEeeR4Rl34dFul8PRRYVebKYZIOLDrm6FsmG%2BrvgJvrsnwnnL2T%2F2Vl%2FDaNOG4W%2BPZWZQD884ZjeZsHfXRUUKPARTsG181NJUMemUyTvYT%2BJ59MRTKnGH%2FVEbMs5VUvbMIxogOr3kUrBQuR2yFv%2FDYYKLtRzyeZvyidliouB9rmvAlL7j8V8cpmYhb5MOq%2BydkGOpYBv8%2BgZ60lkqnm0qofBaQl9h%2BKThBiMwQXNQQ%2BUhcH98AdC2YE5UnYTBmOIWhF1lML7oXcC5tpwYEdqph7IMPWJPNZEmUbizKTNHE5cJLXJ152wXazDgHpSBJIuj%2B%2F84gm77xeQNT72ScOcAihpM89MDnVVqwVZWTOah0ICnVFjlCf4NWNf6bkL93X04c11p0xtu%2BdIyIK&X-Amz-Signature=654348bda29f365b35085aaae2220a19e022da066c67c8d4070191b9724d70c7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=8b58926c2dc6091f&x-notion-source=api)


</details>

<details>
<summary>[Subset Sum Problem ](https://www.geeksforgeeks.org/problems/subset-sum-problem-1611555638/1)- Given an array, return true if a subset exists whose total is equal to target S</summary>
- How is this same as 0/1 Knapsack?  We are trying to include/exclude such that the sum adds up to W as in 0/1 knapsack

![Him_in_hon.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/69a1c905-9003-4298-b76e-e9be5f918415/Him_in_hon.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YBG4SD5X%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T183433Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIGvftNVwqR%2FrMb%2BtkPRbh3CB89sQHx0nvVdJujkiYRIkAiEA3OXiPpMw3K1%2BWOhb%2Bc6tTuujCxJQuDMoPa8cj8R1tHkqlwQIw%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDLLRT3pmFwLZ3bG1dyrrA4pExQAs7dalh1xn7THDpp%2BhifMCXYqZrkDSDRBf5C6Hjr28szQhhQZfeUl2CREDV9Q%2BVk28nSyEEhbHPOokqy8IGhNpOgYoniSFLYP%2Bv2Ct9Hksjk3ie23S7Gg3qFPAfQMipyu1bO4KzXujtZbH4TtuabiLEJ%2BZWG3WdJYDOp%2F%2BjRYf%2BHrQWClJKWrRBiiyGsAn1ZKBldSKJBVXKJ0MWAO0awsbvTIBuqOKAlXAPAe7rpFAv8217IuN7VwPEbAhsasmQlUMVJ%2Fn27Htgx3zmZdlKcTlcCNne3gwnjU0ZX6Pla74NOsthF%2BoKPkKTrTduY70ryxn6EtXlKaiMqlQjjQjfTMsM9GtlfuExTwktp8SZHgm49H0D7kSZ1zeqfsV5rWzgKFD04e5fIQCmU84k4T%2F3TRll2QA0d1OYteNQs%2BvyglkXyyYFARY2%2FRGjZfSoBt6Z8DhCKl4g%2FG82lWTZf3JgB5n34sKzPFwE96DZZz1udup0rEay52RZYCO8SaVBaZYANGndoj%2Ffm3wfFG8jLwavL7bsewyu0ObHot2UNpbmFdp5bJoaqn9f6zXG%2B6GHUZ5G8Ymb%2BZm23nFS%2FA1zseIczm4fq%2FRvelAZKojHbfAyUkjXZxS4imi4uYV7VpCE0DU2TDMoFMd7KzlMKvMytkGOpYBIDbP8zpZ%2BVoMky0mYRk508z6BD10uZHcRELNMXZgkOjcPRoICu5DxZFZHqK3Y6JwHg1HT1kv76qj95cWDq8OnWrVAlaj9Dyde0sSpDiSlPL1QMOtIzdgMHPOFkKwMamZkal0BvRajOiWqGtqUweeAD67A%2BfDitLhYFeKqCHa4pqQIeEkNiUontZ55a5rQ4y3PGI6v9LE&X-Amz-Signature=7c34dea2bf59430c13fce4069c69f5f6ad964c7f1ae16ef27747789b33b2492a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=8873277588fb28f1&x-notion-source=api)


![Sp_2_-_This_antil_the_matrix.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/dcaa4dc5-a991-44bb-b59e-488af2f5ba03/Sp_2_-_This_antil_the_matrix.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667W3LB3WX%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T183433Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIEDe2fMP8jy3g44n9kwcUTTkYm856j2qmCcvRXA6%2B34RAiBAhAp%2BCCQFsgeY2sqd2gDK4hi6No8x%2F2FGfo8Mb1KbNiqXBAi%2B%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMj5kyBeRJDN80Di2VKusDWG8ztmyrVxPinLRAU5QzqPA%2BQXmZPtzdFj1EL7LWDeXnJ5Wo%2Fl24iA8r%2Blrj7nT7rO4Caf6vx5ny1uvQBSfmZtU8yfytRQ0qhqJJL3qq%2FokmCL28k1LAJYkRr2oMb7ukAgh5JFlPOT9%2FtCYScIgiwpDp9K6fkcs5OBjwwIM5wGDo6jod6eqOYclzmAq3sBn0GxKbJQESq3PSZKkUdsNjCnrsgYDa5nn5yMn5ahyZTYrSO1a6rCGS%2BSI1zR3t3QK4W7L8lUT%2By10zvLiFkHRy4qxmHYmhsDDh4%2FQ8nbcE0WyXVB2IzEcDWhJnA7l3je5UCtuWYJ%2BjDx2yMHIqzdY%2Bn69YISxYkvJqO3eEHQlmlP1%2B7CaV4bVFaQm1TEiV4PzMI5qcYW6U1pvgRt86MZeDgpF4Un2T53SnLwk1ND8e2JEamWODIi3%2Bha4DDCBHAubnaI6%2Bodhf6rlOjKXNZe9YTtLt38gdLFsCD6U4CEgeBFwaz%2BRA75KkKt1iXbWjk2YIJ3NjUCfnry4dCa60I8MRYHpt0r7umtY%2FILpbNC%2FKpSVSue3kUQM9ZV8qRo5TAZTtLLLS7yMqxI0a0BVXt%2F51CLMPtyU1nM3kDWMMrPZ1jE0%2Bc7rQlQz577jGQVnqYDM0uqZVgO6eDsk39DkwycHJ2QY6lwEq2tlJip7f5TwldM3DUw4cUc8hUoUfz%2B0ERPsqi9pkygXSCq064bGFQUDBijj4wRGVa7Epns03I2S5lskWUabM1vVuOvbExWb3hzEgE6Kr9Y%2FCnfqPU%2B7LP7WQIMtSdMEGEU0M9xLitdh9oUp5CYgKop8kT0kQAH6%2Fk5E2rQ79WtSsHfXU%2Fa7gwBhh36bjJvKDfNIbHo5T&X-Amz-Signature=ebed3f5e144b8999becaa581a32953d6acfae996e971c6b7cb1a0536796de644&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0b16aa61fdbf2530&x-notion-source=api)


![IMG_5023.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/09ac20c0-ad69-4872-b088-54dbf4149c88/IMG_5023.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667W3LB3WX%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T183433Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIEDe2fMP8jy3g44n9kwcUTTkYm856j2qmCcvRXA6%2B34RAiBAhAp%2BCCQFsgeY2sqd2gDK4hi6No8x%2F2FGfo8Mb1KbNiqXBAi%2B%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMj5kyBeRJDN80Di2VKusDWG8ztmyrVxPinLRAU5QzqPA%2BQXmZPtzdFj1EL7LWDeXnJ5Wo%2Fl24iA8r%2Blrj7nT7rO4Caf6vx5ny1uvQBSfmZtU8yfytRQ0qhqJJL3qq%2FokmCL28k1LAJYkRr2oMb7ukAgh5JFlPOT9%2FtCYScIgiwpDp9K6fkcs5OBjwwIM5wGDo6jod6eqOYclzmAq3sBn0GxKbJQESq3PSZKkUdsNjCnrsgYDa5nn5yMn5ahyZTYrSO1a6rCGS%2BSI1zR3t3QK4W7L8lUT%2By10zvLiFkHRy4qxmHYmhsDDh4%2FQ8nbcE0WyXVB2IzEcDWhJnA7l3je5UCtuWYJ%2BjDx2yMHIqzdY%2Bn69YISxYkvJqO3eEHQlmlP1%2B7CaV4bVFaQm1TEiV4PzMI5qcYW6U1pvgRt86MZeDgpF4Un2T53SnLwk1ND8e2JEamWODIi3%2Bha4DDCBHAubnaI6%2Bodhf6rlOjKXNZe9YTtLt38gdLFsCD6U4CEgeBFwaz%2BRA75KkKt1iXbWjk2YIJ3NjUCfnry4dCa60I8MRYHpt0r7umtY%2FILpbNC%2FKpSVSue3kUQM9ZV8qRo5TAZTtLLLS7yMqxI0a0BVXt%2F51CLMPtyU1nM3kDWMMrPZ1jE0%2Bc7rQlQz577jGQVnqYDM0uqZVgO6eDsk39DkwycHJ2QY6lwEq2tlJip7f5TwldM3DUw4cUc8hUoUfz%2B0ERPsqi9pkygXSCq064bGFQUDBijj4wRGVa7Epns03I2S5lskWUabM1vVuOvbExWb3hzEgE6Kr9Y%2FCnfqPU%2B7LP7WQIMtSdMEGEU0M9xLitdh9oUp5CYgKop8kT0kQAH6%2Fk5E2rQ79WtSsHfXU%2Fa7gwBhh36bjJvKDfNIbHo5T&X-Amz-Signature=688e03c572314a4bca1e58b99cbbb66bb45fb93a954a5cd4fe665c7ad2e9db7f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=c8a19a64d743e986&x-notion-source=api)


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
