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

![New_Note.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fc30da06-f738-4c2c-a16f-77a084f018eb/New_Note.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Z52HFWAT%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T150559Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEG4aCXVzLXdlc3QtMiJIMEYCIQCJrjlS8fgV5sRpRlKdDYxqjY%2F6LG13NnFLVCtDswOvIgIhAJK3ERBhUzIHS3av8KJ0NzAoIm%2BRjN2HB6%2FS%2F%2Fb%2FUcKQKo4ECDYQABoMNjM3NDIzMTgzODA1IgwlpCbxhUsozUD7QHMq6wM0aA68g34%2F91CiuEtigQ%2BesOc79uV%2Bu%2BPGgxBighB8r2fuFd3CafV3nylls6%2B7EZZg7X0AoWqWFdlr8MgZv8AQ2g3p75sja3AyCdRFcfW5w9Y3pUSPwkXw2rkyujDrmczBf7mUqqrej7gFL9fLAUWZLRqa9ng2T7Mo3pcDo8Fk1sYyaouNJ1%2BxcA5dQ%2BmBwJhXExBgvLBRBEQy10A3gVdOGhcxWuYW0ct9g2%2BJ40W%2FkCpVBHl56harYQxAgFcmohRz6kS7GAdG3%2BOo0OrExtnMbDFNMQdL50c16BWOfWyEuqWhlbeA1BizC3woHIOF3vAwis%2FkOByYQDJdsQOTMIxPcdhZGxpXMTpbykVp0sLnXegFz7eKAJVi8SlActhzEVteJ86babVT%2BA6VkR%2BNwB1WqtCIQgraJgJcSUxki1mXlCw1JQWVXZe9UYsxylnRgutrg91lmboIttBnZFtexWk%2B5tO2pY%2F2bsba2GIrBt8QkCvxBcsjPtBeE5lZm4boiFZNSEVKq%2BTVNXD%2Bt%2F1OtN423ebY9xeAaNnnMNcsUXEr2Cqg9%2FWhXl%2FkLhltylzmFKlHUMAu%2BT%2Bfp2KboStpHxSK5A0ip2i83%2BOmet2yHBzmaGEM7VHkyzQa6%2Fpaqez%2BQGPKkZW1grU4GqcRWDCWhOTZBjqVAbjEb7AGDRtfHc%2FWHZdltGvIp54iapQG%2BLBUacyZD7lIXQ9Ron5f5PqmUKdnoCnYig1j3yF8G17fmEEA%2F4rJetSE7uslfxgP55W1WUCBP1TLddosKNmp9AvtNIuO3xOfU8OLT8tm4wPlJFNnaNgIopq8ck6RezcXvQg45BD1hPoA7XAMG%2BMovz67vRSy5OP1xYKTjOM%2B&X-Amz-Signature=95e8ddc41cc1ec279303a0dc4b4e25f925d59cb78972c9cb9bd6c29ce837301b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0c039cf9deb5b866&x-notion-source=api)


![IMG_5016.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/10332961-23e6-45c8-ac92-2ca0f365732b/IMG_5016.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Z52HFWAT%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T150559Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEG4aCXVzLXdlc3QtMiJIMEYCIQCJrjlS8fgV5sRpRlKdDYxqjY%2F6LG13NnFLVCtDswOvIgIhAJK3ERBhUzIHS3av8KJ0NzAoIm%2BRjN2HB6%2FS%2F%2Fb%2FUcKQKo4ECDYQABoMNjM3NDIzMTgzODA1IgwlpCbxhUsozUD7QHMq6wM0aA68g34%2F91CiuEtigQ%2BesOc79uV%2Bu%2BPGgxBighB8r2fuFd3CafV3nylls6%2B7EZZg7X0AoWqWFdlr8MgZv8AQ2g3p75sja3AyCdRFcfW5w9Y3pUSPwkXw2rkyujDrmczBf7mUqqrej7gFL9fLAUWZLRqa9ng2T7Mo3pcDo8Fk1sYyaouNJ1%2BxcA5dQ%2BmBwJhXExBgvLBRBEQy10A3gVdOGhcxWuYW0ct9g2%2BJ40W%2FkCpVBHl56harYQxAgFcmohRz6kS7GAdG3%2BOo0OrExtnMbDFNMQdL50c16BWOfWyEuqWhlbeA1BizC3woHIOF3vAwis%2FkOByYQDJdsQOTMIxPcdhZGxpXMTpbykVp0sLnXegFz7eKAJVi8SlActhzEVteJ86babVT%2BA6VkR%2BNwB1WqtCIQgraJgJcSUxki1mXlCw1JQWVXZe9UYsxylnRgutrg91lmboIttBnZFtexWk%2B5tO2pY%2F2bsba2GIrBt8QkCvxBcsjPtBeE5lZm4boiFZNSEVKq%2BTVNXD%2Bt%2F1OtN423ebY9xeAaNnnMNcsUXEr2Cqg9%2FWhXl%2FkLhltylzmFKlHUMAu%2BT%2Bfp2KboStpHxSK5A0ip2i83%2BOmet2yHBzmaGEM7VHkyzQa6%2Fpaqez%2BQGPKkZW1grU4GqcRWDCWhOTZBjqVAbjEb7AGDRtfHc%2FWHZdltGvIp54iapQG%2BLBUacyZD7lIXQ9Ron5f5PqmUKdnoCnYig1j3yF8G17fmEEA%2F4rJetSE7uslfxgP55W1WUCBP1TLddosKNmp9AvtNIuO3xOfU8OLT8tm4wPlJFNnaNgIopq8ck6RezcXvQg45BD1hPoA7XAMG%2BMovz67vRSy5OP1xYKTjOM%2B&X-Amz-Signature=95b28ebff2445b60dfb8539e88421d47fe06ff71bbdcac1cedd651895a3d6f1a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=93c511c5b7c325cb&x-notion-source=api)


![IMG_5018.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/71d60d4b-b1fd-4980-ad3c-eb689eca2606/IMG_5018.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Z52HFWAT%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T150559Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEG4aCXVzLXdlc3QtMiJIMEYCIQCJrjlS8fgV5sRpRlKdDYxqjY%2F6LG13NnFLVCtDswOvIgIhAJK3ERBhUzIHS3av8KJ0NzAoIm%2BRjN2HB6%2FS%2F%2Fb%2FUcKQKo4ECDYQABoMNjM3NDIzMTgzODA1IgwlpCbxhUsozUD7QHMq6wM0aA68g34%2F91CiuEtigQ%2BesOc79uV%2Bu%2BPGgxBighB8r2fuFd3CafV3nylls6%2B7EZZg7X0AoWqWFdlr8MgZv8AQ2g3p75sja3AyCdRFcfW5w9Y3pUSPwkXw2rkyujDrmczBf7mUqqrej7gFL9fLAUWZLRqa9ng2T7Mo3pcDo8Fk1sYyaouNJ1%2BxcA5dQ%2BmBwJhXExBgvLBRBEQy10A3gVdOGhcxWuYW0ct9g2%2BJ40W%2FkCpVBHl56harYQxAgFcmohRz6kS7GAdG3%2BOo0OrExtnMbDFNMQdL50c16BWOfWyEuqWhlbeA1BizC3woHIOF3vAwis%2FkOByYQDJdsQOTMIxPcdhZGxpXMTpbykVp0sLnXegFz7eKAJVi8SlActhzEVteJ86babVT%2BA6VkR%2BNwB1WqtCIQgraJgJcSUxki1mXlCw1JQWVXZe9UYsxylnRgutrg91lmboIttBnZFtexWk%2B5tO2pY%2F2bsba2GIrBt8QkCvxBcsjPtBeE5lZm4boiFZNSEVKq%2BTVNXD%2Bt%2F1OtN423ebY9xeAaNnnMNcsUXEr2Cqg9%2FWhXl%2FkLhltylzmFKlHUMAu%2BT%2Bfp2KboStpHxSK5A0ip2i83%2BOmet2yHBzmaGEM7VHkyzQa6%2Fpaqez%2BQGPKkZW1grU4GqcRWDCWhOTZBjqVAbjEb7AGDRtfHc%2FWHZdltGvIp54iapQG%2BLBUacyZD7lIXQ9Ron5f5PqmUKdnoCnYig1j3yF8G17fmEEA%2F4rJetSE7uslfxgP55W1WUCBP1TLddosKNmp9AvtNIuO3xOfU8OLT8tm4wPlJFNnaNgIopq8ck6RezcXvQg45BD1hPoA7XAMG%2BMovz67vRSy5OP1xYKTjOM%2B&X-Amz-Signature=5c3d4e8b43133bdf039d4dfb737fcd546a54e2b89c243d8e044c3694e9780432&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=20a35afcb95ec051&x-notion-source=api)


![e0b602d1-e284-4d12-9f97-9c0da6b269fd.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/04534d47-52bd-41da-b25a-3ee7ec40f969/e0b602d1-e284-4d12-9f97-9c0da6b269fd.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667KJIELJL%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T150559Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGoaCXVzLXdlc3QtMiJGMEQCIEKr14pkl8%2BlHSvwLVQh%2FM44Lzy2FBzVn8EJWpVjaDGAAiBGfWUuOUYKf2WmenYDj10BWDy4KsU9zzFElNmyJEAbKSqOBAgyEAAaDDYzNzQyMzE4MzgwNSIMAa19Zol1fhvxN5nOKusD4WrZ4NUPWV%2BeAg6s9tkb%2B1RgHnTwMAjRZVHhibrVcKwh1e2KlgUoRn7hU5X%2FsWzi%2F7jKXRsr%2B6KQxGMwKAKN8uw3U1fJ1zbLy2%2BNXofl8uD2%2BD7crFp7vDuZh%2F%2BcNt13FqCU3uXfBgSzYDDovyqsXzalSghbVK%2B2NE32IkW7sfzLVWnVktHylV6P%2FSXH55ELDEMz1y4jtDKmwNPgfI2BuXZejkARi%2B90VTg24hj1%2FYxftpyFImi85JkaMBO58HpM0DE2prLpbAkKFXCnXfpOtJibRQoQBdMAej92o5%2Fy5ncmKkTzv7KkadCSK1tXL6PG60SParD59gRXAcx6YpK9yxI0Zl0b2osRPPuVwVfTCh%2B5nczrYrRXjE%2FCvEcQQxOuexgqtgN%2F2iVFnet%2BaXLxo7CJsHMFwDS0lPChUguSeaWohVXprew8XwweFfy8bt7Cs1u8NcWMQaumYs6Tbcxs0TZu%2FUjUaecj834e1XsL0fMlylKRjIoK2Ae6DRO6JXP%2FfpDqxxNyFavVv0LxngaH9qb2VnsCQJp9hGB%2FytRgvcDJcJRTtVeNrXcennLizud2Rnrn%2BMtPgyP4CrRTtX%2FkgitJNiZUw0iEWqBseAJWSSJtwVpaHmnjsuH6POUUho1BBO2SfAFPCjFHCUgw9oXj2QY6lwEmUb6hspuv7%2FrloJoyxHG2EvjaVvuh%2FZkHPYQBF4yZ%2BxzElB%2Fyb4axePb0EomCRVkBcHjqbEXamLdsCj6Oh%2BXw%2BWuB%2FPodbk7%2F9Y24bA35MLQgpG0WCei0nkb9BkcPMTvoH43PX6qBXBOYMvSYrBICtdiWrcivZT6IOBMXk%2FhH37WuH8J%2FksBRAwhjyhGw7h%2B0%2FyNJf3y0&X-Amz-Signature=85522afdeb1944b0212a8240dc43eaca49deab04866e9bf415147bba988d4872&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=dc9df012f75def01&x-notion-source=api)


![IMG_5017.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/d394bc01-d8d5-4fb8-9a76-ab7046fd24f6/IMG_5017.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667KJIELJL%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T150559Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGoaCXVzLXdlc3QtMiJGMEQCIEKr14pkl8%2BlHSvwLVQh%2FM44Lzy2FBzVn8EJWpVjaDGAAiBGfWUuOUYKf2WmenYDj10BWDy4KsU9zzFElNmyJEAbKSqOBAgyEAAaDDYzNzQyMzE4MzgwNSIMAa19Zol1fhvxN5nOKusD4WrZ4NUPWV%2BeAg6s9tkb%2B1RgHnTwMAjRZVHhibrVcKwh1e2KlgUoRn7hU5X%2FsWzi%2F7jKXRsr%2B6KQxGMwKAKN8uw3U1fJ1zbLy2%2BNXofl8uD2%2BD7crFp7vDuZh%2F%2BcNt13FqCU3uXfBgSzYDDovyqsXzalSghbVK%2B2NE32IkW7sfzLVWnVktHylV6P%2FSXH55ELDEMz1y4jtDKmwNPgfI2BuXZejkARi%2B90VTg24hj1%2FYxftpyFImi85JkaMBO58HpM0DE2prLpbAkKFXCnXfpOtJibRQoQBdMAej92o5%2Fy5ncmKkTzv7KkadCSK1tXL6PG60SParD59gRXAcx6YpK9yxI0Zl0b2osRPPuVwVfTCh%2B5nczrYrRXjE%2FCvEcQQxOuexgqtgN%2F2iVFnet%2BaXLxo7CJsHMFwDS0lPChUguSeaWohVXprew8XwweFfy8bt7Cs1u8NcWMQaumYs6Tbcxs0TZu%2FUjUaecj834e1XsL0fMlylKRjIoK2Ae6DRO6JXP%2FfpDqxxNyFavVv0LxngaH9qb2VnsCQJp9hGB%2FytRgvcDJcJRTtVeNrXcennLizud2Rnrn%2BMtPgyP4CrRTtX%2FkgitJNiZUw0iEWqBseAJWSSJtwVpaHmnjsuH6POUUho1BBO2SfAFPCjFHCUgw9oXj2QY6lwEmUb6hspuv7%2FrloJoyxHG2EvjaVvuh%2FZkHPYQBF4yZ%2BxzElB%2Fyb4axePb0EomCRVkBcHjqbEXamLdsCj6Oh%2BXw%2BWuB%2FPodbk7%2F9Y24bA35MLQgpG0WCei0nkb9BkcPMTvoH43PX6qBXBOYMvSYrBICtdiWrcivZT6IOBMXk%2FhH37WuH8J%2FksBRAwhjyhGw7h%2B0%2FyNJf3y0&X-Amz-Signature=83977fc7daaa340f63fcd52833cbdd7cbc4902b5d34a6fdf18110487472faf13&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=641ebbfa5a9afdfb&x-notion-source=api)


![IMG_5019.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fbaaf07e-b836-4861-b202-a74ed548abb8/IMG_5019.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667KJIELJL%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T150559Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGoaCXVzLXdlc3QtMiJGMEQCIEKr14pkl8%2BlHSvwLVQh%2FM44Lzy2FBzVn8EJWpVjaDGAAiBGfWUuOUYKf2WmenYDj10BWDy4KsU9zzFElNmyJEAbKSqOBAgyEAAaDDYzNzQyMzE4MzgwNSIMAa19Zol1fhvxN5nOKusD4WrZ4NUPWV%2BeAg6s9tkb%2B1RgHnTwMAjRZVHhibrVcKwh1e2KlgUoRn7hU5X%2FsWzi%2F7jKXRsr%2B6KQxGMwKAKN8uw3U1fJ1zbLy2%2BNXofl8uD2%2BD7crFp7vDuZh%2F%2BcNt13FqCU3uXfBgSzYDDovyqsXzalSghbVK%2B2NE32IkW7sfzLVWnVktHylV6P%2FSXH55ELDEMz1y4jtDKmwNPgfI2BuXZejkARi%2B90VTg24hj1%2FYxftpyFImi85JkaMBO58HpM0DE2prLpbAkKFXCnXfpOtJibRQoQBdMAej92o5%2Fy5ncmKkTzv7KkadCSK1tXL6PG60SParD59gRXAcx6YpK9yxI0Zl0b2osRPPuVwVfTCh%2B5nczrYrRXjE%2FCvEcQQxOuexgqtgN%2F2iVFnet%2BaXLxo7CJsHMFwDS0lPChUguSeaWohVXprew8XwweFfy8bt7Cs1u8NcWMQaumYs6Tbcxs0TZu%2FUjUaecj834e1XsL0fMlylKRjIoK2Ae6DRO6JXP%2FfpDqxxNyFavVv0LxngaH9qb2VnsCQJp9hGB%2FytRgvcDJcJRTtVeNrXcennLizud2Rnrn%2BMtPgyP4CrRTtX%2FkgitJNiZUw0iEWqBseAJWSSJtwVpaHmnjsuH6POUUho1BBO2SfAFPCjFHCUgw9oXj2QY6lwEmUb6hspuv7%2FrloJoyxHG2EvjaVvuh%2FZkHPYQBF4yZ%2BxzElB%2Fyb4axePb0EomCRVkBcHjqbEXamLdsCj6Oh%2BXw%2BWuB%2FPodbk7%2F9Y24bA35MLQgpG0WCei0nkb9BkcPMTvoH43PX6qBXBOYMvSYrBICtdiWrcivZT6IOBMXk%2FhH37WuH8J%2FksBRAwhjyhGw7h%2B0%2FyNJf3y0&X-Amz-Signature=9516dcb4b5c949d99db623fb22c5b3d5ef7e709d00ee11a33e56d3c1d14f5d95&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=67e32b065681a1d8&x-notion-source=api)


![43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/800820a1-f0c0-432c-bc83-8a0f01a31eb4/43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667KJIELJL%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T150559Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGoaCXVzLXdlc3QtMiJGMEQCIEKr14pkl8%2BlHSvwLVQh%2FM44Lzy2FBzVn8EJWpVjaDGAAiBGfWUuOUYKf2WmenYDj10BWDy4KsU9zzFElNmyJEAbKSqOBAgyEAAaDDYzNzQyMzE4MzgwNSIMAa19Zol1fhvxN5nOKusD4WrZ4NUPWV%2BeAg6s9tkb%2B1RgHnTwMAjRZVHhibrVcKwh1e2KlgUoRn7hU5X%2FsWzi%2F7jKXRsr%2B6KQxGMwKAKN8uw3U1fJ1zbLy2%2BNXofl8uD2%2BD7crFp7vDuZh%2F%2BcNt13FqCU3uXfBgSzYDDovyqsXzalSghbVK%2B2NE32IkW7sfzLVWnVktHylV6P%2FSXH55ELDEMz1y4jtDKmwNPgfI2BuXZejkARi%2B90VTg24hj1%2FYxftpyFImi85JkaMBO58HpM0DE2prLpbAkKFXCnXfpOtJibRQoQBdMAej92o5%2Fy5ncmKkTzv7KkadCSK1tXL6PG60SParD59gRXAcx6YpK9yxI0Zl0b2osRPPuVwVfTCh%2B5nczrYrRXjE%2FCvEcQQxOuexgqtgN%2F2iVFnet%2BaXLxo7CJsHMFwDS0lPChUguSeaWohVXprew8XwweFfy8bt7Cs1u8NcWMQaumYs6Tbcxs0TZu%2FUjUaecj834e1XsL0fMlylKRjIoK2Ae6DRO6JXP%2FfpDqxxNyFavVv0LxngaH9qb2VnsCQJp9hGB%2FytRgvcDJcJRTtVeNrXcennLizud2Rnrn%2BMtPgyP4CrRTtX%2FkgitJNiZUw0iEWqBseAJWSSJtwVpaHmnjsuH6POUUho1BBO2SfAFPCjFHCUgw9oXj2QY6lwEmUb6hspuv7%2FrloJoyxHG2EvjaVvuh%2FZkHPYQBF4yZ%2BxzElB%2Fyb4axePb0EomCRVkBcHjqbEXamLdsCj6Oh%2BXw%2BWuB%2FPodbk7%2F9Y24bA35MLQgpG0WCei0nkb9BkcPMTvoH43PX6qBXBOYMvSYrBICtdiWrcivZT6IOBMXk%2FhH37WuH8J%2FksBRAwhjyhGw7h%2B0%2FyNJf3y0&X-Amz-Signature=ca466733a465a50b56d274d9647210d73739838b42259121b055173852262f3b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d37d6ab49a44e095&x-notion-source=api)


</details>

<details>
<summary>[Subset Sum Problem ](https://www.geeksforgeeks.org/problems/subset-sum-problem-1611555638/1)- Given an array, return true if a subset exists whose total is equal to target S</summary>
- How is this same as 0/1 Knapsack?  We are trying to include/exclude such that the sum adds up to W as in 0/1 knapsack

![Him_in_hon.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/69a1c905-9003-4298-b76e-e9be5f918415/Him_in_hon.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466V7AQESAM%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T150600Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEG8aCXVzLXdlc3QtMiJGMEQCICNvHD00Sh5ECTisdjWANpSDHgc9s2KJ6qjn5ENDVsSWAiARCPo0%2BT064S9v2LSNRZxzPNhMbYqvKRMryr%2FOFBlYXyqOBAg3EAAaDDYzNzQyMzE4MzgwNSIMyLoWaxq76EcxS5RBKusDqNA7MdofbERVHOSg%2B%2FnnkuhpG9Erdyezbvblrb0KGbuStKP78IFITafvKfX24%2BweLRvpKnw9s2cNhdjt%2FEhblVn54AFXBh48DJ8C4fF2t%2BZWiPDiC7uWw40aFRFKvHYrTrZOqyfGwmBHlqmkvb8F4nGJTXtnedgPBDcxRe5sgaUTDkl%2Fr0SnAa1qUB5gG%2BBuPIEH10uptiGPE%2FgDJHrgrgL4LZ5vRbUfoCUk7VvDediR0mb2c4nhAOf8B%2Fu4xXYHY6yiexkyvJJ1TVgbxAuEvivwzklg3O1%2FBCkOlD3vqteNGo8plUPiNWlA4O%2FSrun0mgXfUAiN5zlMpiJIsWrPdRGigtwz2KA1yTerA2obhy4O%2B9dLMGwCl01LZd6njRuAK4YN32XSKmNs2r1bHY74kdAiThvQx2LcQPSf2U%2BFY5AIxViVdWVFqygJbpk5begOSlaryn5GcqrvQKpwMrBJinikEnx%2F%2BTkxYvbp8fTYwo6jVZoLr9bP4ooMehd6t1XqI2XnLop4ghlD9vHd0A92tMQ5L5vFPeFgY%2FbVFXeJygVAF7Lfq4cFvKAdEhau7AikUFesWh2tKy40vcIP6VqZpzHBb%2FGCQygeC3vh0vRm4i5MXpV9oNV0o4%2BlL%2BuTJucaMwe1PbOj%2BXx3134w7pXk2QY6lwHIrH%2B1Y1KBo5A2bQOyCSvMiXYAO4ZrLTAlsJr4tKrCmsYVrg6D6eHbVp11NBlGThe5Pt8rrdaBOjp1qkP1QwDRyitnqrTHZbSfCEjFhPqSuKtdO0WjmudGYpYe3M7h%2Fgh0yq4zDXwc5xhm%2Bb1sYMy0EEEnWsJbCmRRP9wZaw0SSCINB4qR%2BfQCDj0ckD7mMa4cRNhotJqy&X-Amz-Signature=c78ad5530859fd6ee41b52f6b31607caabedc9905af3211d67744c972f9190f0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4b28d349702a8b45&x-notion-source=api)


![Sp_2_-_This_antil_the_matrix.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/dcaa4dc5-a991-44bb-b59e-488af2f5ba03/Sp_2_-_This_antil_the_matrix.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TPDNU3PO%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T150600Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEG8aCXVzLXdlc3QtMiJHMEUCIQCg1tzpvDFMbWDHJlqZ0IqHQfPJ5RX7HRrXzNUPWFrPhQIgB7PUFtct%2BLqBkryoRqE3Q0%2FKuLOuAFOIzVJ5OWJG5XAqjgQINxAAGgw2Mzc0MjMxODM4MDUiDEJkBACQ44rGEtq3xCrrAzIjhx5OjkPnhrLs3fRA3NADS%2BTbrQ2IC%2BdF9TSgaL8E%2FPHUbvpi%2Bil9Tl82nY1iE%2BmErQ3jEdKpBdJSSRCZp77YENFrXbNEY4Cnseth6MXSgfZchBVyh1lGUP3g2NaXRbDCeJJAc4ppE%2B1tbOd3Q%2FgfqPdtMZLIJLqbLl0HK5QpSQ3sRT03v0Sqd0BekSNxqqQNrYw83Enu0bU07uuHytdAA0uo8mxT%2BvKTslOdpISWSChkqlSgSSXwhTiQbZkx1bL7AZTIr4zWLQ24qqzh%2FvNoiHy1D7PcmuINq9UbE2xrapWKYl39eltB9Ru80hN0naiQ%2FuxIgFR95d0feHWt%2F6jya5b0N5uZZo90f4KXSVyVyohII7kJTCU%2FJA1bXckViTeUNMsUyTFhpczgLHdNZ9fUlSoAEOxo78%2B%2BcL453t5YNoLRd5ZiigNPJokkIWbaGAoGIIWAoy2IYqP1C%2FqX3bDSxrFKyCSi%2FwWx8p4w7Lmdf0JCfDV8eb%2FAvGZaZ9jJ0smNr2Fs%2BirTVlNe90ZUknrujv7evxpxMDNj4mNmyvdHdXueqYsgA4btFk5iehmDS%2BCzmzwtJtOIzcKaLisb5GDEgcLKdF4BNaUu3m5bfLrr8O8Tf02fDOsHk8hFEmIft53%2F%2Fp2UvhaNaGOtMJKP5NkGOpYB0Sw0CiLtlHbpg%2BUdAnS9BUoSGt0cphCIh5fdQQU4cvUGIeI0riuanNdpdlhbw%2B2HxHB%2BjHEHsXRvNLB6Uu6xN6OXWcBayZoXt%2BRuJ3GgRmIvCZhDGCIQQ72tzjlgRDxhaTU41OXcxedIVlT8Y3bnZAqwTBEZJD6Myh%2F19gAumHjDm%2Fx0GXrlegZdEFwmtwcrlxas95Bl&X-Amz-Signature=126cb074dfe5add093eec81958e152d303b4c6923f7d255b9c271dfe9b82eaf0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=f9f10d8c6bfc8a99&x-notion-source=api)


![IMG_5023.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/09ac20c0-ad69-4872-b088-54dbf4149c88/IMG_5023.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TPDNU3PO%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T150600Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEG8aCXVzLXdlc3QtMiJHMEUCIQCg1tzpvDFMbWDHJlqZ0IqHQfPJ5RX7HRrXzNUPWFrPhQIgB7PUFtct%2BLqBkryoRqE3Q0%2FKuLOuAFOIzVJ5OWJG5XAqjgQINxAAGgw2Mzc0MjMxODM4MDUiDEJkBACQ44rGEtq3xCrrAzIjhx5OjkPnhrLs3fRA3NADS%2BTbrQ2IC%2BdF9TSgaL8E%2FPHUbvpi%2Bil9Tl82nY1iE%2BmErQ3jEdKpBdJSSRCZp77YENFrXbNEY4Cnseth6MXSgfZchBVyh1lGUP3g2NaXRbDCeJJAc4ppE%2B1tbOd3Q%2FgfqPdtMZLIJLqbLl0HK5QpSQ3sRT03v0Sqd0BekSNxqqQNrYw83Enu0bU07uuHytdAA0uo8mxT%2BvKTslOdpISWSChkqlSgSSXwhTiQbZkx1bL7AZTIr4zWLQ24qqzh%2FvNoiHy1D7PcmuINq9UbE2xrapWKYl39eltB9Ru80hN0naiQ%2FuxIgFR95d0feHWt%2F6jya5b0N5uZZo90f4KXSVyVyohII7kJTCU%2FJA1bXckViTeUNMsUyTFhpczgLHdNZ9fUlSoAEOxo78%2B%2BcL453t5YNoLRd5ZiigNPJokkIWbaGAoGIIWAoy2IYqP1C%2FqX3bDSxrFKyCSi%2FwWx8p4w7Lmdf0JCfDV8eb%2FAvGZaZ9jJ0smNr2Fs%2BirTVlNe90ZUknrujv7evxpxMDNj4mNmyvdHdXueqYsgA4btFk5iehmDS%2BCzmzwtJtOIzcKaLisb5GDEgcLKdF4BNaUu3m5bfLrr8O8Tf02fDOsHk8hFEmIft53%2F%2Fp2UvhaNaGOtMJKP5NkGOpYB0Sw0CiLtlHbpg%2BUdAnS9BUoSGt0cphCIh5fdQQU4cvUGIeI0riuanNdpdlhbw%2B2HxHB%2BjHEHsXRvNLB6Uu6xN6OXWcBayZoXt%2BRuJ3GgRmIvCZhDGCIQQ72tzjlgRDxhaTU41OXcxedIVlT8Y3bnZAqwTBEZJD6Myh%2F19gAumHjDm%2Fx0GXrlegZdEFwmtwcrlxas95Bl&X-Amz-Signature=2b18f466adb595002da6773916d306dd134955141336e70891bbcbb0d0e46a0a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=3654127d04624de3&x-notion-source=api)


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
