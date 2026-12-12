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

![New_Note.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fc30da06-f738-4c2c-a16f-77a084f018eb/New_Note.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RJI2VTSO%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T234210Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEH0aCXVzLXdlc3QtMiJHMEUCIQCe%2Fc%2BDtU3PiGQQP5%2B0fggi0Fh1GJHki20pNDBdxzwh7QIgTa6O%2FY%2F5sVT7viEssqNhWWJvPXlUjPKTgf3yB8aGbH0q%2FwMIRRAAGgw2Mzc0MjMxODM4MDUiDCqsFUrXU7OyiEwshircA71GmYGWJh%2FoAjs5PXYdHYWalFWOPt0JSIMe1wIQqYGybA%2FQIBTJ0DjQqT2uvMy16B7zDo0CWroUgtfCI5RcCzEXSgJl2y39HxwfXFuvh4PJ2hdDhJEHo%2BksmBibDEXzrl3H1dseVOaRq5g5ksE9Ugm7K%2Bkiywz7oXgj9Bklc6Vt%2BfiKFoKRI9iz3nrVK6lUfQuNtWEBLtSzWAIHoSrDu5MMonq7gEJpSlH9LTy3GUITDl5VtqBNGU5Ya4zfxj91FaYUe5FISGuIqtP%2FdsXumZEAJksHx28DX2lAcoL1GrIXFmRK1wx4al5pReEMzr8EMo99gShDYEhjTxgjNC8PYPsZm8KOA5K0womwcAKAaJlN1Oq%2F9NPo4FN7uQHNadVHbAtjLyowX7w5CG%2Ffz%2FwW51zyrsOpYXi6q%2Fmzg07eETZfcLVADjsGxCvRpj7z3QtM2y%2FQV%2B3yZeLOFDZskbEeKkkUAsQGJ9d4jwCCgJBVz4pD7GckxM%2FpJMKm8FAsXihgkKYhdwrzd6GRxNg45Oaro30x64MbmygtXl8FV2dQtR8L8zXoFZUarxSvQ1r%2BaPNFYwm0wvR6ki9xNe7kmMUPWYldpkGN4V10BrtsuIAezyFWHO3O8FLkLZqqLtwZMITY9tgGOqUBr4Wr%2BpjQpbXaazU6zAOIVwLSSTgU%2BmlmObdMmyFqv8MTD%2FE2uo9VpzG9wdgjNCSojmBtwwte8sJAN4hsA59lIk6MS3FCGqeUV%2FJdD9eCr%2FtG69l1F8JGJaZYaEtGzUYyyr%2BrMvtk4Ss9eqBysWU6MEK%2Fcfm4FnrlnLMHXzB%2BrYVXDxbVk1R9tp1Cyh7hvNl%2BNp8uoVtBqrge2le1Fy6wKXaYFdz%2B&X-Amz-Signature=87f162349459812fb7f58f0087189b7275e90d179d77477c6c8409f0a3d0d87c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=9cf8ae6043cdc4be&x-notion-source=api)


![IMG_5016.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/10332961-23e6-45c8-ac92-2ca0f365732b/IMG_5016.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RJI2VTSO%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T234210Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEH0aCXVzLXdlc3QtMiJHMEUCIQCe%2Fc%2BDtU3PiGQQP5%2B0fggi0Fh1GJHki20pNDBdxzwh7QIgTa6O%2FY%2F5sVT7viEssqNhWWJvPXlUjPKTgf3yB8aGbH0q%2FwMIRRAAGgw2Mzc0MjMxODM4MDUiDCqsFUrXU7OyiEwshircA71GmYGWJh%2FoAjs5PXYdHYWalFWOPt0JSIMe1wIQqYGybA%2FQIBTJ0DjQqT2uvMy16B7zDo0CWroUgtfCI5RcCzEXSgJl2y39HxwfXFuvh4PJ2hdDhJEHo%2BksmBibDEXzrl3H1dseVOaRq5g5ksE9Ugm7K%2Bkiywz7oXgj9Bklc6Vt%2BfiKFoKRI9iz3nrVK6lUfQuNtWEBLtSzWAIHoSrDu5MMonq7gEJpSlH9LTy3GUITDl5VtqBNGU5Ya4zfxj91FaYUe5FISGuIqtP%2FdsXumZEAJksHx28DX2lAcoL1GrIXFmRK1wx4al5pReEMzr8EMo99gShDYEhjTxgjNC8PYPsZm8KOA5K0womwcAKAaJlN1Oq%2F9NPo4FN7uQHNadVHbAtjLyowX7w5CG%2Ffz%2FwW51zyrsOpYXi6q%2Fmzg07eETZfcLVADjsGxCvRpj7z3QtM2y%2FQV%2B3yZeLOFDZskbEeKkkUAsQGJ9d4jwCCgJBVz4pD7GckxM%2FpJMKm8FAsXihgkKYhdwrzd6GRxNg45Oaro30x64MbmygtXl8FV2dQtR8L8zXoFZUarxSvQ1r%2BaPNFYwm0wvR6ki9xNe7kmMUPWYldpkGN4V10BrtsuIAezyFWHO3O8FLkLZqqLtwZMITY9tgGOqUBr4Wr%2BpjQpbXaazU6zAOIVwLSSTgU%2BmlmObdMmyFqv8MTD%2FE2uo9VpzG9wdgjNCSojmBtwwte8sJAN4hsA59lIk6MS3FCGqeUV%2FJdD9eCr%2FtG69l1F8JGJaZYaEtGzUYyyr%2BrMvtk4Ss9eqBysWU6MEK%2Fcfm4FnrlnLMHXzB%2BrYVXDxbVk1R9tp1Cyh7hvNl%2BNp8uoVtBqrge2le1Fy6wKXaYFdz%2B&X-Amz-Signature=f40765ea11694077956871b682afb804a9e8031fb09fb39437d829beaf62fa7f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=011cebe59daf1fc7&x-notion-source=api)


![IMG_5018.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/71d60d4b-b1fd-4980-ad3c-eb689eca2606/IMG_5018.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RJI2VTSO%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T234210Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEH0aCXVzLXdlc3QtMiJHMEUCIQCe%2Fc%2BDtU3PiGQQP5%2B0fggi0Fh1GJHki20pNDBdxzwh7QIgTa6O%2FY%2F5sVT7viEssqNhWWJvPXlUjPKTgf3yB8aGbH0q%2FwMIRRAAGgw2Mzc0MjMxODM4MDUiDCqsFUrXU7OyiEwshircA71GmYGWJh%2FoAjs5PXYdHYWalFWOPt0JSIMe1wIQqYGybA%2FQIBTJ0DjQqT2uvMy16B7zDo0CWroUgtfCI5RcCzEXSgJl2y39HxwfXFuvh4PJ2hdDhJEHo%2BksmBibDEXzrl3H1dseVOaRq5g5ksE9Ugm7K%2Bkiywz7oXgj9Bklc6Vt%2BfiKFoKRI9iz3nrVK6lUfQuNtWEBLtSzWAIHoSrDu5MMonq7gEJpSlH9LTy3GUITDl5VtqBNGU5Ya4zfxj91FaYUe5FISGuIqtP%2FdsXumZEAJksHx28DX2lAcoL1GrIXFmRK1wx4al5pReEMzr8EMo99gShDYEhjTxgjNC8PYPsZm8KOA5K0womwcAKAaJlN1Oq%2F9NPo4FN7uQHNadVHbAtjLyowX7w5CG%2Ffz%2FwW51zyrsOpYXi6q%2Fmzg07eETZfcLVADjsGxCvRpj7z3QtM2y%2FQV%2B3yZeLOFDZskbEeKkkUAsQGJ9d4jwCCgJBVz4pD7GckxM%2FpJMKm8FAsXihgkKYhdwrzd6GRxNg45Oaro30x64MbmygtXl8FV2dQtR8L8zXoFZUarxSvQ1r%2BaPNFYwm0wvR6ki9xNe7kmMUPWYldpkGN4V10BrtsuIAezyFWHO3O8FLkLZqqLtwZMITY9tgGOqUBr4Wr%2BpjQpbXaazU6zAOIVwLSSTgU%2BmlmObdMmyFqv8MTD%2FE2uo9VpzG9wdgjNCSojmBtwwte8sJAN4hsA59lIk6MS3FCGqeUV%2FJdD9eCr%2FtG69l1F8JGJaZYaEtGzUYyyr%2BrMvtk4Ss9eqBysWU6MEK%2Fcfm4FnrlnLMHXzB%2BrYVXDxbVk1R9tp1Cyh7hvNl%2BNp8uoVtBqrge2le1Fy6wKXaYFdz%2B&X-Amz-Signature=ebd5ce2488cb59a5e46033900dd695b9c75803c5e5b1f92f5534976ff1b4b542&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=c4411d9edcb356e4&x-notion-source=api)


![e0b602d1-e284-4d12-9f97-9c0da6b269fd.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/04534d47-52bd-41da-b25a-3ee7ec40f969/e0b602d1-e284-4d12-9f97-9c0da6b269fd.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SNNZWIAL%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T234210Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEH0aCXVzLXdlc3QtMiJIMEYCIQDymBcOowa8SxMB6azPm7YGwWTRMYiF1k3yPOxi9yrhWQIhANPf3C%2F6qNEQHxidmRm9S5WCr4C91yWcM66DKLDZ0nR6Kv8DCEUQABoMNjM3NDIzMTgzODA1IgwYXbPHHWFg6g6P1hwq3ANEwCmaEcKisQTHDSi0hCwkGUPqrCb6Wb4ipNmPaK2wKMJAmiXpuO1GifHPaPc0WiXsVp8RmCvgUhzGiWheHLFjBkdTx8nzp7zWFsRNVI3WIwI%2Fpqjxc6N5bEO49gkw22nz%2BtvpaOFVx7AuVLqbAUmmMBGlRKF0epDUR8MMEE699PIQitmkgIn%2FjRRaPZui1RlOfb73fosjRbzTsujH6pMeNoeBwV%2F07l3LYD2zhG2zHpcvzvUjvuiXdvBnj9tCqOw%2BgRSHQ3osS96QY6dwNlyEs6aZmtXlu0%2Fb588fmlY4QHNg0u%2FKTpEXtn6hrUAkM0DfGuQAkGb7ucwHLtORJGV9nM4do79Ah%2BTxEcPZZQrABh%2BqGPk9K%2BCmeCENjpnDnAQSU4r89GEO1Xk9iC3QbyJV%2F38jTv8asOTZKcQXTjfkWpCwlb6eWm1GBdy2fx18fSS6Dd6tnJYDqgO0rWcue6s3GYk0nvc3YrqhXvZtj3kJGPMlMeNrFgO5h5%2Ft1bdbbVkcXMuK3kDF5QcWNvmT7l97uzGYArpm2mG8HYXqzvWW%2BpoIvfF5cXwzRDuNDN2xPI5wrm7NETL%2FK%2BnH%2BKDOxy%2BlRNICx6OQpQ9pGESYpsfT6bCm2wuCyetBj42HljCf2vbYBjqkARKmztX5cR4TFy2yvAKOy6SxbO77sNHfXw%2F69qUepuutCryv1Gqa0NikqVaEJfN812QiEH3uC57CvCsjfjTp6IlrQeipIy54z6bpJMq8Y5Oc2gzsmdRzkMIVD5KlPbxWQHTc8gehBuL6rPFhnLS6S0GMj38Idkm%2FpdeG%2FT7u%2FZPoxb5gJZrmMY1sdtbe%2FkAz0mLKVRUktEbM5OjlP0Nu0WEx2K2q&X-Amz-Signature=ab70f2406c310ea3ba21c0e9b7a511cd9d54382f02b05f41748272ba5f5d75fa&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=31e05bf6f53f0cee&x-notion-source=api)


![IMG_5017.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/d394bc01-d8d5-4fb8-9a76-ab7046fd24f6/IMG_5017.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SNNZWIAL%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T234210Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEH0aCXVzLXdlc3QtMiJIMEYCIQDymBcOowa8SxMB6azPm7YGwWTRMYiF1k3yPOxi9yrhWQIhANPf3C%2F6qNEQHxidmRm9S5WCr4C91yWcM66DKLDZ0nR6Kv8DCEUQABoMNjM3NDIzMTgzODA1IgwYXbPHHWFg6g6P1hwq3ANEwCmaEcKisQTHDSi0hCwkGUPqrCb6Wb4ipNmPaK2wKMJAmiXpuO1GifHPaPc0WiXsVp8RmCvgUhzGiWheHLFjBkdTx8nzp7zWFsRNVI3WIwI%2Fpqjxc6N5bEO49gkw22nz%2BtvpaOFVx7AuVLqbAUmmMBGlRKF0epDUR8MMEE699PIQitmkgIn%2FjRRaPZui1RlOfb73fosjRbzTsujH6pMeNoeBwV%2F07l3LYD2zhG2zHpcvzvUjvuiXdvBnj9tCqOw%2BgRSHQ3osS96QY6dwNlyEs6aZmtXlu0%2Fb588fmlY4QHNg0u%2FKTpEXtn6hrUAkM0DfGuQAkGb7ucwHLtORJGV9nM4do79Ah%2BTxEcPZZQrABh%2BqGPk9K%2BCmeCENjpnDnAQSU4r89GEO1Xk9iC3QbyJV%2F38jTv8asOTZKcQXTjfkWpCwlb6eWm1GBdy2fx18fSS6Dd6tnJYDqgO0rWcue6s3GYk0nvc3YrqhXvZtj3kJGPMlMeNrFgO5h5%2Ft1bdbbVkcXMuK3kDF5QcWNvmT7l97uzGYArpm2mG8HYXqzvWW%2BpoIvfF5cXwzRDuNDN2xPI5wrm7NETL%2FK%2BnH%2BKDOxy%2BlRNICx6OQpQ9pGESYpsfT6bCm2wuCyetBj42HljCf2vbYBjqkARKmztX5cR4TFy2yvAKOy6SxbO77sNHfXw%2F69qUepuutCryv1Gqa0NikqVaEJfN812QiEH3uC57CvCsjfjTp6IlrQeipIy54z6bpJMq8Y5Oc2gzsmdRzkMIVD5KlPbxWQHTc8gehBuL6rPFhnLS6S0GMj38Idkm%2FpdeG%2FT7u%2FZPoxb5gJZrmMY1sdtbe%2FkAz0mLKVRUktEbM5OjlP0Nu0WEx2K2q&X-Amz-Signature=c571dabdd20d48f14dbc5230cc0b13574c76e9324847e53f267e493dfdc34695&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=33b8c4e38c8a68b7&x-notion-source=api)


![IMG_5019.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fbaaf07e-b836-4861-b202-a74ed548abb8/IMG_5019.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SNNZWIAL%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T234210Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEH0aCXVzLXdlc3QtMiJIMEYCIQDymBcOowa8SxMB6azPm7YGwWTRMYiF1k3yPOxi9yrhWQIhANPf3C%2F6qNEQHxidmRm9S5WCr4C91yWcM66DKLDZ0nR6Kv8DCEUQABoMNjM3NDIzMTgzODA1IgwYXbPHHWFg6g6P1hwq3ANEwCmaEcKisQTHDSi0hCwkGUPqrCb6Wb4ipNmPaK2wKMJAmiXpuO1GifHPaPc0WiXsVp8RmCvgUhzGiWheHLFjBkdTx8nzp7zWFsRNVI3WIwI%2Fpqjxc6N5bEO49gkw22nz%2BtvpaOFVx7AuVLqbAUmmMBGlRKF0epDUR8MMEE699PIQitmkgIn%2FjRRaPZui1RlOfb73fosjRbzTsujH6pMeNoeBwV%2F07l3LYD2zhG2zHpcvzvUjvuiXdvBnj9tCqOw%2BgRSHQ3osS96QY6dwNlyEs6aZmtXlu0%2Fb588fmlY4QHNg0u%2FKTpEXtn6hrUAkM0DfGuQAkGb7ucwHLtORJGV9nM4do79Ah%2BTxEcPZZQrABh%2BqGPk9K%2BCmeCENjpnDnAQSU4r89GEO1Xk9iC3QbyJV%2F38jTv8asOTZKcQXTjfkWpCwlb6eWm1GBdy2fx18fSS6Dd6tnJYDqgO0rWcue6s3GYk0nvc3YrqhXvZtj3kJGPMlMeNrFgO5h5%2Ft1bdbbVkcXMuK3kDF5QcWNvmT7l97uzGYArpm2mG8HYXqzvWW%2BpoIvfF5cXwzRDuNDN2xPI5wrm7NETL%2FK%2BnH%2BKDOxy%2BlRNICx6OQpQ9pGESYpsfT6bCm2wuCyetBj42HljCf2vbYBjqkARKmztX5cR4TFy2yvAKOy6SxbO77sNHfXw%2F69qUepuutCryv1Gqa0NikqVaEJfN812QiEH3uC57CvCsjfjTp6IlrQeipIy54z6bpJMq8Y5Oc2gzsmdRzkMIVD5KlPbxWQHTc8gehBuL6rPFhnLS6S0GMj38Idkm%2FpdeG%2FT7u%2FZPoxb5gJZrmMY1sdtbe%2FkAz0mLKVRUktEbM5OjlP0Nu0WEx2K2q&X-Amz-Signature=30ef3afdcdc1fb3a8d4855cc99f9ca1754dd4e96b1e7bd8cdd0602931ef1f1ee&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=cc30fa2b30a59219&x-notion-source=api)


![43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/800820a1-f0c0-432c-bc83-8a0f01a31eb4/43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SNNZWIAL%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T234210Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEH0aCXVzLXdlc3QtMiJIMEYCIQDymBcOowa8SxMB6azPm7YGwWTRMYiF1k3yPOxi9yrhWQIhANPf3C%2F6qNEQHxidmRm9S5WCr4C91yWcM66DKLDZ0nR6Kv8DCEUQABoMNjM3NDIzMTgzODA1IgwYXbPHHWFg6g6P1hwq3ANEwCmaEcKisQTHDSi0hCwkGUPqrCb6Wb4ipNmPaK2wKMJAmiXpuO1GifHPaPc0WiXsVp8RmCvgUhzGiWheHLFjBkdTx8nzp7zWFsRNVI3WIwI%2Fpqjxc6N5bEO49gkw22nz%2BtvpaOFVx7AuVLqbAUmmMBGlRKF0epDUR8MMEE699PIQitmkgIn%2FjRRaPZui1RlOfb73fosjRbzTsujH6pMeNoeBwV%2F07l3LYD2zhG2zHpcvzvUjvuiXdvBnj9tCqOw%2BgRSHQ3osS96QY6dwNlyEs6aZmtXlu0%2Fb588fmlY4QHNg0u%2FKTpEXtn6hrUAkM0DfGuQAkGb7ucwHLtORJGV9nM4do79Ah%2BTxEcPZZQrABh%2BqGPk9K%2BCmeCENjpnDnAQSU4r89GEO1Xk9iC3QbyJV%2F38jTv8asOTZKcQXTjfkWpCwlb6eWm1GBdy2fx18fSS6Dd6tnJYDqgO0rWcue6s3GYk0nvc3YrqhXvZtj3kJGPMlMeNrFgO5h5%2Ft1bdbbVkcXMuK3kDF5QcWNvmT7l97uzGYArpm2mG8HYXqzvWW%2BpoIvfF5cXwzRDuNDN2xPI5wrm7NETL%2FK%2BnH%2BKDOxy%2BlRNICx6OQpQ9pGESYpsfT6bCm2wuCyetBj42HljCf2vbYBjqkARKmztX5cR4TFy2yvAKOy6SxbO77sNHfXw%2F69qUepuutCryv1Gqa0NikqVaEJfN812QiEH3uC57CvCsjfjTp6IlrQeipIy54z6bpJMq8Y5Oc2gzsmdRzkMIVD5KlPbxWQHTc8gehBuL6rPFhnLS6S0GMj38Idkm%2FpdeG%2FT7u%2FZPoxb5gJZrmMY1sdtbe%2FkAz0mLKVRUktEbM5OjlP0Nu0WEx2K2q&X-Amz-Signature=144d1896eacf3ba1c2964a24334bfec9bb85bbddba6cf9cab93d39df8071c61d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=8936566e2ce5d2dd&x-notion-source=api)


</details>

<details>
<summary>[Subset Sum Problem ](https://www.geeksforgeeks.org/problems/subset-sum-problem-1611555638/1)- Given an array, return true if a subset exists whose total is equal to target S</summary>
- How is this same as 0/1 Knapsack?  We are trying to include/exclude such that the sum adds up to W as in 0/1 knapsack

![Him_in_hon.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/69a1c905-9003-4298-b76e-e9be5f918415/Him_in_hon.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466423DOCGB%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T234211Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEH0aCXVzLXdlc3QtMiJGMEQCIHSk2GXF3mb%2Fe7duysFs5YKy7XREu2EvzeBZuNIiePpHAiB52bxiaz%2B9Hc%2F02Iw%2B6YgK9dHECqf3lIxdNUM%2FFo2Ovir%2FAwhEEAAaDDYzNzQyMzE4MzgwNSIMdcI85%2FWS6mGzZgKVKtwDsTFYZPtvegwjYRzxF4PrO%2B327GdIlKOJeP97zD%2BQaFETz27xds1dVVo0EOQLn2%2FfWYoe2yetN6A3TqV4M9iJsgxyJyL2yu%2Bii2%2BvPkBY2XB7I5W9Qy950wAn71iec%2FkgrmsX%2BT1pFxPrdghTQccDm88TY1TRqyMJgLQyoBvFIZt2yB7roKNm4oqgcmb%2BXSJFGuNsvl5dCBTOrn7sznKyhSS%2FCbgeII0SP%2FAByGHGBPxRJZRaKaebE463FBcpgDNrMt4Q3%2Fk8sxAlcsX66mdmeGCDOCByqz5WXHbw06DNoibFlYA6CBQh%2BKlqRwW9hr86yCo7zBwA21b4KIkJNWQ3ue0sIh%2BdmgnXsZf4zPV8pw04x7pTZi9DPM3S3kCRhh3I3aPuA4AZtopFLbI39toigB23nEW9%2F7meraC2fd99udDQSze3%2BN40yDdOrkL0E%2FDnMnyiOlpuKwZwpOPEDarndrgkl9hTLxBSFNjEsEjfViU5kOncSGBwNIHcSReJsiyZafVX8b4bNXVvaDBjOxNxgRB2BVwz8SHSmta3qKa37BC%2FRZ20gpsVRxlijv7rd5oOjjIC4oOZ4PJ8%2F5w7lFYLUvhbt11HhQ3uQNjRFE8fph0mqot0PCYRZaPrHZQw7dj22AY6pgEo6TL6mL4xSXBBin0KEemi8vwAqb%2BCFQSGsA%2BVAIcbXyivX5ox8G6XBCqB3NqluFdDX45dveSwve5c3ndbaq2m58ZF6czwHBt5vPtPH5N6RmyHGcppxFOiQNDd1vFvSNrdafeIVGbpbEffN14S4g60erJciVJpRdxPYGPxjBX9FeClKf2WfXnvsW5o30wTCRIT%2Bb3Yhyhj3PT5maKNWvvwYie3G5af&X-Amz-Signature=df3bca675339368f5f8fdb07a8ce9829d6f6a09b4a6ce358049d494be1b29ad0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=2a478e451e18d78d&x-notion-source=api)


![Sp_2_-_This_antil_the_matrix.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/dcaa4dc5-a991-44bb-b59e-488af2f5ba03/Sp_2_-_This_antil_the_matrix.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46645BCTYBL%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T234211Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEH0aCXVzLXdlc3QtMiJHMEUCIGqrxeNS%2BZzIChO74aIY6jOUE3Fx2MOabIUuKlHvIaubAiEAxwGRnPkkC%2FMZvwChy7z1ZziJMwf%2Bc2bNBEeaKwK62AAq%2FwMIRRAAGgw2Mzc0MjMxODM4MDUiDICgt%2FfH0wB26OhoHircAwrDaR1blf3RDJZkyXHR65mcQOy%2B0C%2BrkVzLmqbn0Xq%2FdAb3qAxfJ6k1fPSdkTGUmdFFcqI0vU7rZK7srnIGeRXkQ9UJoKEyPzLgE5xO9hRUd5i4s2FN04NeaNWS4iUt1eK8HWZPZC4McgaLXHDVs4oUQ1VeYfmj4ZTEZXYcExe1%2BC01IqJccbqaCBqwWOa%2BZpIT9VDjvySJyfntlyoNkbFu9rEkQhFp%2BVE8Sral4mUdSy57UubtTOg%2FZyaxSxmSbdnTM2tah7En62Wwo7hHsTdHOVmBssfa75Te8uUJ8rtihaoyh%2FaMysu5RIbDtpUHSfYo0QSdsm5QzScO9dND4FIAd2f%2BJhR80Ot27mvxxu0QJIT8nAwsgHdfA8iwxQbzYK%2BdO2KKwq7WwXH%2B%2BmEZtqfeSZdyECpmGZBcytE5Sj4gPE%2BCjKjfnYbOrF0JqZ7JD5dNGRJ3PGC7MbL5xDOox%2Fx3XYzsMqlw%2F0aJQgfitf1Iza15nQd%2FibeEWARCY7g2safguKqwTi8Pf40XPGAVV73SHDO31%2BI2BMdgsJojjo%2BCybG%2BFHUdnlwZofelN4Z0XCp7sqtE%2F93kKiZf9DFccgNUZ74%2FoUQtcGKLmVTOKNO2Vgzml8DE8BYAKnJVMM%2Fa9tgGOqUBxRp%2FEdpfvg99TMLGjGbjwfHUWDDSV8uVtI4YHsc1RCL5OTD0TbgvMXrbEWaPytoXV06mQdXECsrnRen29wE89u1%2BOweReNcucoX25HIVG5NveGd9Ymb%2BWZzUWu3Ys%2BLxaY9nxYR9ipsa2S1VBlh63n%2BytVvSg6Cs18BbpOfX%2Fnc5rAQvf9tO%2FxvsaA8I%2FAl4z3fpq9ha43YPV451tF4gmmrfIjOf&X-Amz-Signature=ea8be00b617880b9a13e12c789e9b1303186e8d7c60522eb313e811d16c1a6cf&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=222b14fccf5473ae&x-notion-source=api)


![IMG_5023.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/09ac20c0-ad69-4872-b088-54dbf4149c88/IMG_5023.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46645BCTYBL%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T234211Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEH0aCXVzLXdlc3QtMiJHMEUCIGqrxeNS%2BZzIChO74aIY6jOUE3Fx2MOabIUuKlHvIaubAiEAxwGRnPkkC%2FMZvwChy7z1ZziJMwf%2Bc2bNBEeaKwK62AAq%2FwMIRRAAGgw2Mzc0MjMxODM4MDUiDICgt%2FfH0wB26OhoHircAwrDaR1blf3RDJZkyXHR65mcQOy%2B0C%2BrkVzLmqbn0Xq%2FdAb3qAxfJ6k1fPSdkTGUmdFFcqI0vU7rZK7srnIGeRXkQ9UJoKEyPzLgE5xO9hRUd5i4s2FN04NeaNWS4iUt1eK8HWZPZC4McgaLXHDVs4oUQ1VeYfmj4ZTEZXYcExe1%2BC01IqJccbqaCBqwWOa%2BZpIT9VDjvySJyfntlyoNkbFu9rEkQhFp%2BVE8Sral4mUdSy57UubtTOg%2FZyaxSxmSbdnTM2tah7En62Wwo7hHsTdHOVmBssfa75Te8uUJ8rtihaoyh%2FaMysu5RIbDtpUHSfYo0QSdsm5QzScO9dND4FIAd2f%2BJhR80Ot27mvxxu0QJIT8nAwsgHdfA8iwxQbzYK%2BdO2KKwq7WwXH%2B%2BmEZtqfeSZdyECpmGZBcytE5Sj4gPE%2BCjKjfnYbOrF0JqZ7JD5dNGRJ3PGC7MbL5xDOox%2Fx3XYzsMqlw%2F0aJQgfitf1Iza15nQd%2FibeEWARCY7g2safguKqwTi8Pf40XPGAVV73SHDO31%2BI2BMdgsJojjo%2BCybG%2BFHUdnlwZofelN4Z0XCp7sqtE%2F93kKiZf9DFccgNUZ74%2FoUQtcGKLmVTOKNO2Vgzml8DE8BYAKnJVMM%2Fa9tgGOqUBxRp%2FEdpfvg99TMLGjGbjwfHUWDDSV8uVtI4YHsc1RCL5OTD0TbgvMXrbEWaPytoXV06mQdXECsrnRen29wE89u1%2BOweReNcucoX25HIVG5NveGd9Ymb%2BWZzUWu3Ys%2BLxaY9nxYR9ipsa2S1VBlh63n%2BytVvSg6Cs18BbpOfX%2Fnc5rAQvf9tO%2FxvsaA8I%2FAl4z3fpq9ha43YPV451tF4gmmrfIjOf&X-Amz-Signature=f810c092264d7c7b717f3ad6bfa0770957303c610601f96cdd41eaf0e70295bc&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=c44b22641a8bcf9e&x-notion-source=api)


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
