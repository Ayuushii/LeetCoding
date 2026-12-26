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

![New_Note.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fc30da06-f738-4c2c-a16f-77a084f018eb/New_Note.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VUZDYTTK%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T144102Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEML%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDFNMnEtP%2BtGO8F0N3ERGl7i3bDvwPED8lGc8B9EjDKgAIgR9jeJsYZvsZ%2B0lmObTcug17%2FeX5rqW6NKslQ81A%2BdT8qlwQIiv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDKAYwYrkjpP2EVYnZirrAzmW4mXl2HNCBscUkA875u3Y26Bod0HjYQux4aiWqdjYF9juihuNcREnmDTBMvoQm7Cg6Ejr7pC5jyYUfQOFght9G7qfLBDolRBJ5Y%2FCKVr%2BvomWG5VZraGmUYjqvBw3%2BzYEj24mA3aZnKEl0%2F8yzkZ3A2CihJCf6kOyC0BlnERS2og4m%2BsVhAE5NTmoXoe%2BGj66lbeY81%2FQC9JgWK7ImnaPgwoMLwDofzGT27k0907yD3fxOrGl5jdLFeEkqX9U0f7cqnKlf2lt0YlpX5yDQUN0gCU7%2F8xsqyN0Qgo%2BXhDn6NUEPsk0u0Y3isUQTg4zWG2iGGGahud9d76rGJOkGjJ0hL1y5eGClkOppqZwk7K9gnvcwFbtm%2F8NFdtpZlCd7PSgUh3kfZ3%2ByXmy%2Bvtem7nfks%2BR%2BkcGfdBDgL5rimEDrEzBkmxvvhukX%2B9CVgZ4K%2BtVesjMBlKVXiT4OOBmFwJcp0MFbUrP7a5ntkOk56lEvyV1DxXtMKTkrhNEO6t6bfmTz7AGlqK%2B%2FYeG%2BhjuByHpvZKwUmnraaCWetS2hpcRWcv67JzPuxCodq8GuxZ5D2alu%2Bp3U%2FE%2BMHaWdTEiMkFNN7oemi7bNFRIW54BJqPZF%2Fz9g1M7j6GdcPuBdWyVsW5Z%2FgILWv5%2BP6WSMIKSvtkGOpYBPsnvQcglNWnUUWXaPKZ5BCzgr5gE0YcivsYYu%2BaY204ZNqMjvodpLBjRucreWnswtf6ulqgZUFrIZOQOtFHyPFRRLdqa42%2FDpei7OslHyMYOizUZpf73hoQkd7bMLKq9SnjSGt1D%2B47FZ8k1VqmOYJq%2B5iBcrKSU%2BpRP70eJrAGFpC1ocpzOGP9IIoXA3uTGkQNlNNEz&X-Amz-Signature=baff9353f1b7fbb26223c2072341867f1b020f4a9e3adbf4980f2e61072178fb&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=9fd59994d74b4a48&x-notion-source=api)


![IMG_5016.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/10332961-23e6-45c8-ac92-2ca0f365732b/IMG_5016.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VUZDYTTK%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T144102Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEML%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDFNMnEtP%2BtGO8F0N3ERGl7i3bDvwPED8lGc8B9EjDKgAIgR9jeJsYZvsZ%2B0lmObTcug17%2FeX5rqW6NKslQ81A%2BdT8qlwQIiv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDKAYwYrkjpP2EVYnZirrAzmW4mXl2HNCBscUkA875u3Y26Bod0HjYQux4aiWqdjYF9juihuNcREnmDTBMvoQm7Cg6Ejr7pC5jyYUfQOFght9G7qfLBDolRBJ5Y%2FCKVr%2BvomWG5VZraGmUYjqvBw3%2BzYEj24mA3aZnKEl0%2F8yzkZ3A2CihJCf6kOyC0BlnERS2og4m%2BsVhAE5NTmoXoe%2BGj66lbeY81%2FQC9JgWK7ImnaPgwoMLwDofzGT27k0907yD3fxOrGl5jdLFeEkqX9U0f7cqnKlf2lt0YlpX5yDQUN0gCU7%2F8xsqyN0Qgo%2BXhDn6NUEPsk0u0Y3isUQTg4zWG2iGGGahud9d76rGJOkGjJ0hL1y5eGClkOppqZwk7K9gnvcwFbtm%2F8NFdtpZlCd7PSgUh3kfZ3%2ByXmy%2Bvtem7nfks%2BR%2BkcGfdBDgL5rimEDrEzBkmxvvhukX%2B9CVgZ4K%2BtVesjMBlKVXiT4OOBmFwJcp0MFbUrP7a5ntkOk56lEvyV1DxXtMKTkrhNEO6t6bfmTz7AGlqK%2B%2FYeG%2BhjuByHpvZKwUmnraaCWetS2hpcRWcv67JzPuxCodq8GuxZ5D2alu%2Bp3U%2FE%2BMHaWdTEiMkFNN7oemi7bNFRIW54BJqPZF%2Fz9g1M7j6GdcPuBdWyVsW5Z%2FgILWv5%2BP6WSMIKSvtkGOpYBPsnvQcglNWnUUWXaPKZ5BCzgr5gE0YcivsYYu%2BaY204ZNqMjvodpLBjRucreWnswtf6ulqgZUFrIZOQOtFHyPFRRLdqa42%2FDpei7OslHyMYOizUZpf73hoQkd7bMLKq9SnjSGt1D%2B47FZ8k1VqmOYJq%2B5iBcrKSU%2BpRP70eJrAGFpC1ocpzOGP9IIoXA3uTGkQNlNNEz&X-Amz-Signature=f71031550728cc6e57015179ca863c2f1c0daca162d21cd1fe1b7f31839a7798&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=2e935d464133dffd&x-notion-source=api)


![IMG_5018.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/71d60d4b-b1fd-4980-ad3c-eb689eca2606/IMG_5018.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VUZDYTTK%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T144102Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEML%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDFNMnEtP%2BtGO8F0N3ERGl7i3bDvwPED8lGc8B9EjDKgAIgR9jeJsYZvsZ%2B0lmObTcug17%2FeX5rqW6NKslQ81A%2BdT8qlwQIiv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDKAYwYrkjpP2EVYnZirrAzmW4mXl2HNCBscUkA875u3Y26Bod0HjYQux4aiWqdjYF9juihuNcREnmDTBMvoQm7Cg6Ejr7pC5jyYUfQOFght9G7qfLBDolRBJ5Y%2FCKVr%2BvomWG5VZraGmUYjqvBw3%2BzYEj24mA3aZnKEl0%2F8yzkZ3A2CihJCf6kOyC0BlnERS2og4m%2BsVhAE5NTmoXoe%2BGj66lbeY81%2FQC9JgWK7ImnaPgwoMLwDofzGT27k0907yD3fxOrGl5jdLFeEkqX9U0f7cqnKlf2lt0YlpX5yDQUN0gCU7%2F8xsqyN0Qgo%2BXhDn6NUEPsk0u0Y3isUQTg4zWG2iGGGahud9d76rGJOkGjJ0hL1y5eGClkOppqZwk7K9gnvcwFbtm%2F8NFdtpZlCd7PSgUh3kfZ3%2ByXmy%2Bvtem7nfks%2BR%2BkcGfdBDgL5rimEDrEzBkmxvvhukX%2B9CVgZ4K%2BtVesjMBlKVXiT4OOBmFwJcp0MFbUrP7a5ntkOk56lEvyV1DxXtMKTkrhNEO6t6bfmTz7AGlqK%2B%2FYeG%2BhjuByHpvZKwUmnraaCWetS2hpcRWcv67JzPuxCodq8GuxZ5D2alu%2Bp3U%2FE%2BMHaWdTEiMkFNN7oemi7bNFRIW54BJqPZF%2Fz9g1M7j6GdcPuBdWyVsW5Z%2FgILWv5%2BP6WSMIKSvtkGOpYBPsnvQcglNWnUUWXaPKZ5BCzgr5gE0YcivsYYu%2BaY204ZNqMjvodpLBjRucreWnswtf6ulqgZUFrIZOQOtFHyPFRRLdqa42%2FDpei7OslHyMYOizUZpf73hoQkd7bMLKq9SnjSGt1D%2B47FZ8k1VqmOYJq%2B5iBcrKSU%2BpRP70eJrAGFpC1ocpzOGP9IIoXA3uTGkQNlNNEz&X-Amz-Signature=c32a6e43428fc674b2e7e8068f7546e219dd51fa0ac1e8ad54f32c0a02ac6492&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ab6cb87ac9e99228&x-notion-source=api)


![e0b602d1-e284-4d12-9f97-9c0da6b269fd.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/04534d47-52bd-41da-b25a-3ee7ec40f969/e0b602d1-e284-4d12-9f97-9c0da6b269fd.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466W57DJQBL%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T144103Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEML%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCICJZ6smIUslWsvFFrQ%2FhKrqfoKbKjO9atp3lQpiu5okwAiA69aBoTVLoqKbpX10SemHlgOXiT29JW8pB8e73KSOSbSqXBAiL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMPJydFOTVi90N8JF%2BKusDFKdjenx5tS%2FcDUoNlPW4quHTktyXwYvB46C41jFp5LsAJ1eQVOpAW%2BIJx8bZj4BtrUGAVebhaHNPAEAWO7GQ0Re30899yEIRLoOKUzs2Z4W2STxYj8v5YsQprDwYd5F%2BTncyUXwxnb7Y9oJ%2FTfvY3326Eliy7P1GrDBK4V8hi6nR0D4%2FR4HvgfxAwq%2FDDUj95qYbiQ%2Ffev%2FX%2FhwDoHcdRSEjCwQ7vazWsTPZ6bJznHVRChkz5o7gu4NPR5R%2BtVTZZu26c6Riw1kyiYQC0nE%2FRDo3A2kQ%2FEFFxD7E1jwwjsb4TBrvq5NG2Ua0oIlpnq5rDNW8E2WdClPs%2BVxigasoYtF%2BUcrgpZ35zsX9ea0Daxi6wkeolQbyleZBiBjnOQ2HRckeq%2FUXFHwrUfQMo0l6J2%2BDPS%2Fn%2F4sXgwopFkcnKRjCGgYNMA0Bmu%2BbHom7x6oZjgDtoGhn%2BWXDEpQv9pYR1LxL4yvfbSVXhIuo%2Fo%2BZp0REZVAOvFzbWLpnvkhzVEa3%2FDkNxNxgD%2FHg4x81fOArcEmSt8Bd2A6mutHQMfFLM1b7djyPEdXf%2FM4GDu6e%2FrqL3Ti6gJD7Gb42bA7PkEaIFkOuVOE7j43GzCGkq0I4CSImb3p%2BhjODr7hZzskTUUABpPiEMYyDGK6w48swhpC%2B2QY6lwFiOF%2FrL%2BiBSCxU3vfd%2B32PCjWh5H%2Fb4WsdVKXnzgoLUHSbrqcyJLd8UiwvEnHNOTXgqEnpSDoKOGk2KNTaxPWIbxnR2fuh4xLAPaezY3qHZFGUKvfr%2FsAh3c7EKSw1mR6xZy8KMBRwWjZl9JPQygt1A9O8GoFTeUpiLcw03YPuuZITi1cEz2XH21boP5li722GAfXAnNFl&X-Amz-Signature=0c3034f22c0a30d37e611195b7602a58618be1a261851cfc26967395b94c85e7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a3c427fdb89e5065&x-notion-source=api)


![IMG_5017.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/d394bc01-d8d5-4fb8-9a76-ab7046fd24f6/IMG_5017.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466W57DJQBL%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T144103Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEML%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCICJZ6smIUslWsvFFrQ%2FhKrqfoKbKjO9atp3lQpiu5okwAiA69aBoTVLoqKbpX10SemHlgOXiT29JW8pB8e73KSOSbSqXBAiL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMPJydFOTVi90N8JF%2BKusDFKdjenx5tS%2FcDUoNlPW4quHTktyXwYvB46C41jFp5LsAJ1eQVOpAW%2BIJx8bZj4BtrUGAVebhaHNPAEAWO7GQ0Re30899yEIRLoOKUzs2Z4W2STxYj8v5YsQprDwYd5F%2BTncyUXwxnb7Y9oJ%2FTfvY3326Eliy7P1GrDBK4V8hi6nR0D4%2FR4HvgfxAwq%2FDDUj95qYbiQ%2Ffev%2FX%2FhwDoHcdRSEjCwQ7vazWsTPZ6bJznHVRChkz5o7gu4NPR5R%2BtVTZZu26c6Riw1kyiYQC0nE%2FRDo3A2kQ%2FEFFxD7E1jwwjsb4TBrvq5NG2Ua0oIlpnq5rDNW8E2WdClPs%2BVxigasoYtF%2BUcrgpZ35zsX9ea0Daxi6wkeolQbyleZBiBjnOQ2HRckeq%2FUXFHwrUfQMo0l6J2%2BDPS%2Fn%2F4sXgwopFkcnKRjCGgYNMA0Bmu%2BbHom7x6oZjgDtoGhn%2BWXDEpQv9pYR1LxL4yvfbSVXhIuo%2Fo%2BZp0REZVAOvFzbWLpnvkhzVEa3%2FDkNxNxgD%2FHg4x81fOArcEmSt8Bd2A6mutHQMfFLM1b7djyPEdXf%2FM4GDu6e%2FrqL3Ti6gJD7Gb42bA7PkEaIFkOuVOE7j43GzCGkq0I4CSImb3p%2BhjODr7hZzskTUUABpPiEMYyDGK6w48swhpC%2B2QY6lwFiOF%2FrL%2BiBSCxU3vfd%2B32PCjWh5H%2Fb4WsdVKXnzgoLUHSbrqcyJLd8UiwvEnHNOTXgqEnpSDoKOGk2KNTaxPWIbxnR2fuh4xLAPaezY3qHZFGUKvfr%2FsAh3c7EKSw1mR6xZy8KMBRwWjZl9JPQygt1A9O8GoFTeUpiLcw03YPuuZITi1cEz2XH21boP5li722GAfXAnNFl&X-Amz-Signature=a2058a9831d2250aea785877d3975ab14214b856c77c208c247fa15d4bfb450a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=c94c17fb7f4852c8&x-notion-source=api)


![IMG_5019.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fbaaf07e-b836-4861-b202-a74ed548abb8/IMG_5019.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466W57DJQBL%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T144103Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEML%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCICJZ6smIUslWsvFFrQ%2FhKrqfoKbKjO9atp3lQpiu5okwAiA69aBoTVLoqKbpX10SemHlgOXiT29JW8pB8e73KSOSbSqXBAiL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMPJydFOTVi90N8JF%2BKusDFKdjenx5tS%2FcDUoNlPW4quHTktyXwYvB46C41jFp5LsAJ1eQVOpAW%2BIJx8bZj4BtrUGAVebhaHNPAEAWO7GQ0Re30899yEIRLoOKUzs2Z4W2STxYj8v5YsQprDwYd5F%2BTncyUXwxnb7Y9oJ%2FTfvY3326Eliy7P1GrDBK4V8hi6nR0D4%2FR4HvgfxAwq%2FDDUj95qYbiQ%2Ffev%2FX%2FhwDoHcdRSEjCwQ7vazWsTPZ6bJznHVRChkz5o7gu4NPR5R%2BtVTZZu26c6Riw1kyiYQC0nE%2FRDo3A2kQ%2FEFFxD7E1jwwjsb4TBrvq5NG2Ua0oIlpnq5rDNW8E2WdClPs%2BVxigasoYtF%2BUcrgpZ35zsX9ea0Daxi6wkeolQbyleZBiBjnOQ2HRckeq%2FUXFHwrUfQMo0l6J2%2BDPS%2Fn%2F4sXgwopFkcnKRjCGgYNMA0Bmu%2BbHom7x6oZjgDtoGhn%2BWXDEpQv9pYR1LxL4yvfbSVXhIuo%2Fo%2BZp0REZVAOvFzbWLpnvkhzVEa3%2FDkNxNxgD%2FHg4x81fOArcEmSt8Bd2A6mutHQMfFLM1b7djyPEdXf%2FM4GDu6e%2FrqL3Ti6gJD7Gb42bA7PkEaIFkOuVOE7j43GzCGkq0I4CSImb3p%2BhjODr7hZzskTUUABpPiEMYyDGK6w48swhpC%2B2QY6lwFiOF%2FrL%2BiBSCxU3vfd%2B32PCjWh5H%2Fb4WsdVKXnzgoLUHSbrqcyJLd8UiwvEnHNOTXgqEnpSDoKOGk2KNTaxPWIbxnR2fuh4xLAPaezY3qHZFGUKvfr%2FsAh3c7EKSw1mR6xZy8KMBRwWjZl9JPQygt1A9O8GoFTeUpiLcw03YPuuZITi1cEz2XH21boP5li722GAfXAnNFl&X-Amz-Signature=ae6d3662509db19d3dfc4e6aea1bfaea7c68eeab5b2b6ea5325628bdd1182657&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=79e17396a454e207&x-notion-source=api)


![43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/800820a1-f0c0-432c-bc83-8a0f01a31eb4/43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466W57DJQBL%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T144103Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEML%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCICJZ6smIUslWsvFFrQ%2FhKrqfoKbKjO9atp3lQpiu5okwAiA69aBoTVLoqKbpX10SemHlgOXiT29JW8pB8e73KSOSbSqXBAiL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMPJydFOTVi90N8JF%2BKusDFKdjenx5tS%2FcDUoNlPW4quHTktyXwYvB46C41jFp5LsAJ1eQVOpAW%2BIJx8bZj4BtrUGAVebhaHNPAEAWO7GQ0Re30899yEIRLoOKUzs2Z4W2STxYj8v5YsQprDwYd5F%2BTncyUXwxnb7Y9oJ%2FTfvY3326Eliy7P1GrDBK4V8hi6nR0D4%2FR4HvgfxAwq%2FDDUj95qYbiQ%2Ffev%2FX%2FhwDoHcdRSEjCwQ7vazWsTPZ6bJznHVRChkz5o7gu4NPR5R%2BtVTZZu26c6Riw1kyiYQC0nE%2FRDo3A2kQ%2FEFFxD7E1jwwjsb4TBrvq5NG2Ua0oIlpnq5rDNW8E2WdClPs%2BVxigasoYtF%2BUcrgpZ35zsX9ea0Daxi6wkeolQbyleZBiBjnOQ2HRckeq%2FUXFHwrUfQMo0l6J2%2BDPS%2Fn%2F4sXgwopFkcnKRjCGgYNMA0Bmu%2BbHom7x6oZjgDtoGhn%2BWXDEpQv9pYR1LxL4yvfbSVXhIuo%2Fo%2BZp0REZVAOvFzbWLpnvkhzVEa3%2FDkNxNxgD%2FHg4x81fOArcEmSt8Bd2A6mutHQMfFLM1b7djyPEdXf%2FM4GDu6e%2FrqL3Ti6gJD7Gb42bA7PkEaIFkOuVOE7j43GzCGkq0I4CSImb3p%2BhjODr7hZzskTUUABpPiEMYyDGK6w48swhpC%2B2QY6lwFiOF%2FrL%2BiBSCxU3vfd%2B32PCjWh5H%2Fb4WsdVKXnzgoLUHSbrqcyJLd8UiwvEnHNOTXgqEnpSDoKOGk2KNTaxPWIbxnR2fuh4xLAPaezY3qHZFGUKvfr%2FsAh3c7EKSw1mR6xZy8KMBRwWjZl9JPQygt1A9O8GoFTeUpiLcw03YPuuZITi1cEz2XH21boP5li722GAfXAnNFl&X-Amz-Signature=ed13aaad3adca5788d0795d06c0c8781e35081029ebf67882c0689b47e273cb9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=019ee23e79988f7b&x-notion-source=api)


</details>

<details>
<summary>[Subset Sum Problem ](https://www.geeksforgeeks.org/problems/subset-sum-problem-1611555638/1)- Given an array, return true if a subset exists whose total is equal to target S</summary>
- How is this same as 0/1 Knapsack?  We are trying to include/exclude such that the sum adds up to W as in 0/1 knapsack

![Him_in_hon.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/69a1c905-9003-4298-b76e-e9be5f918415/Him_in_hon.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YSYA4DM2%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T144103Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEML%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCICpfgd5uJ4sAB97xQb1u9Z%2BcWq03zdyy%2BhKeXifqQ%2BYpAiEA5HwBGkGD4sJ5tEJLsRGMH0GHL1dgXen8Z8BDLzZ%2BYQEqlwQIi%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDFk%2FPUgXMmhzy7DadirrAyDHMq67HVwZGlgNe6H9Bo%2FoDxUiuGxIXqPgjeBrMDgY2CF6aEOAvwSJqGGPyz1kFR4tM4MVSVkd33Tql8YKbMovWHyQqdX7MTcirRrsAcw%2Bscm5zl%2Fns4aev%2FxKN8YS8gw3mPvkDxpH36wPT7Egwe5HzYvWZNGPRKInI8PhbY0p14C%2BMdEJeCI6QLJzUu3wCQSQi0KttVGw2flNwhlhFBel3ejOOKgVIcP2gclD56CZCtNInGiCRMu3UPbhoTLMFug0G%2F9D5l6iVzCPGhVI%2F%2BwX6TMNrixpsg1u29K7ifl92kET%2FxOpJGztPJ8twTb0Q%2FabLskCdl6GKHA3ItQXHFgwL68aPWxUAS4Y%2Fe0uutSoVGRJCdX%2FfBfLXFvrIuqhSIKC9nW7mf0WoZQME1Irqfd6KSVd1hzOhNq3mVRxmR5bAbN0vVWYWghaboNo4CGAVYZtGFsObQ%2BuVEXhu%2Fe8LwP9eytAPlllmCMgNeZiCOMWVGVao7UJcxxhuYwVEugyTlsf04YCREwz%2BkXitmuGh1YZNWpHNPwlafdTFF%2Fhylve7jr1Dy7gPS63zFqECJ3u6YeK4TwvYn8VgC8ilkUG9iVmp4Tw9TzHyf2rW5ImkEwfNm8i8UA4XBD5G0wbxR4EaIfniXGntha9X2j9MIKfvtkGOpYB100c0CcP4Igv6v9t%2BocGcJgDIekTxBnoL4CSXB5nbezoNVP8m4wFK39qeuzOZ2buTIq8oxU6sTxIiemfUbpqyXXjkh8RPyDSHP8R7LFhgKcFw6G3BEYHOuzMro1PVfu1e6Es40RofBIlVHiu99sgHG%2BpKtlXhq4i2fgTrh7X3D%2F5PNGKlEO5csnJyeI8uV1Gd30cxBuB&X-Amz-Signature=591218613caa3cfecfe5900b736f16bcc42f2a01d07d510f4a86f8111d3f1cca&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ca73c5f6a16f984f&x-notion-source=api)


![Sp_2_-_This_antil_the_matrix.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/dcaa4dc5-a991-44bb-b59e-488af2f5ba03/Sp_2_-_This_antil_the_matrix.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VDHNQAYH%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T144103Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEML%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCvcsiY3h5MzOLJfQlnsuAL%2B7NM%2BcdX%2FENFyxQ3cEoNuQIgeoWwDoJ%2BwLtqfiXa0PMLHK90gSjKaQ8dkBJnp3fGJFsqlwQIi%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDGGgh%2BhR9877owf4yyrrA4JJTzvfYgjmgzGRnBkWcuniftjjPxTTfoEuQ%2BwGx0nhzF1M4SVs2sW46Rw4zsfxv0KGZa977qUcB%2FfESr0KfRDTRpu7tsNnF6x5%2F2wFGISyikMNnRbZl2Sxho5T%2BHPOj%2BFvSfszAbOJEkbfTmnYhZdyVoQ6RtYta2g5oeGooI6vMMkL6b03bcBibvPiqpyRbuPHcHk4pBX8IP%2FScQ8%2B%2Bwe921Di6h9bCNFmJyq6ZAH%2FUgIQrCg7ZNA8X4OsLdULpMXVLuryaS2VjeBmwEmU0V4FkNg6XJeY8QfUHu4NkH%2FIwnQHtOIcjewbV%2FQbgVmek0v7DGrvzVye4OPj%2BvLfkse3FgsqYMBSKM0ld2Nz9VDCRuvKUF5F9lr99Vn%2FZhUOw%2B9d1b4Zt58ZKG44mNWvAd8mqx3ILfnCl1chNbg%2F1NKIZ7F5Ql%2FcLWLKYsfpMUxH5tk%2FC2t%2BRWoOwHeWZnct1ufG1S0dFlcy3zH5hqlQJss7v9LT%2BOvjQufMaSqoY5habi6BEbJH5BomgLfOWdjeXG2XQuoL4UQapRyUAq9pfqc70XAGpL%2FY%2B2Gnr4H2ynZUCB8Oxodl6wj2j7J5ThCAdN2B8UM7RZzIzq6ZpYn77OwnYCYzJCc81nqxE7ElhGVCBJYfA5lGEM%2F94VyzMKSTvtkGOpYBzH33%2FBG99lBqI0LHpnbzQoFRcTiSwqPFAbxX8jqhevwrGpQLC1UtelXIU%2FSCe9bB24kUjlujOiu3JtxKci%2FjuItyHeoa0ZfOyaArguzavN5s%2FsU5GX94LKRFAFNXnGqr8y1BaVx6INpaiRDVolnLIkKgdT%2BPnVSmjpzGjOjI4%2Fd5946bnrVrtHJ%2B46cWDlEm04OJk4py&X-Amz-Signature=095dabcde3aa90eb432d7a63b9660e294474d4a74d111f84f0d5e8c6b129b1d6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=6601587cf9826cbc&x-notion-source=api)


![IMG_5023.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/09ac20c0-ad69-4872-b088-54dbf4149c88/IMG_5023.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VDHNQAYH%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T144103Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEML%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCvcsiY3h5MzOLJfQlnsuAL%2B7NM%2BcdX%2FENFyxQ3cEoNuQIgeoWwDoJ%2BwLtqfiXa0PMLHK90gSjKaQ8dkBJnp3fGJFsqlwQIi%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDGGgh%2BhR9877owf4yyrrA4JJTzvfYgjmgzGRnBkWcuniftjjPxTTfoEuQ%2BwGx0nhzF1M4SVs2sW46Rw4zsfxv0KGZa977qUcB%2FfESr0KfRDTRpu7tsNnF6x5%2F2wFGISyikMNnRbZl2Sxho5T%2BHPOj%2BFvSfszAbOJEkbfTmnYhZdyVoQ6RtYta2g5oeGooI6vMMkL6b03bcBibvPiqpyRbuPHcHk4pBX8IP%2FScQ8%2B%2Bwe921Di6h9bCNFmJyq6ZAH%2FUgIQrCg7ZNA8X4OsLdULpMXVLuryaS2VjeBmwEmU0V4FkNg6XJeY8QfUHu4NkH%2FIwnQHtOIcjewbV%2FQbgVmek0v7DGrvzVye4OPj%2BvLfkse3FgsqYMBSKM0ld2Nz9VDCRuvKUF5F9lr99Vn%2FZhUOw%2B9d1b4Zt58ZKG44mNWvAd8mqx3ILfnCl1chNbg%2F1NKIZ7F5Ql%2FcLWLKYsfpMUxH5tk%2FC2t%2BRWoOwHeWZnct1ufG1S0dFlcy3zH5hqlQJss7v9LT%2BOvjQufMaSqoY5habi6BEbJH5BomgLfOWdjeXG2XQuoL4UQapRyUAq9pfqc70XAGpL%2FY%2B2Gnr4H2ynZUCB8Oxodl6wj2j7J5ThCAdN2B8UM7RZzIzq6ZpYn77OwnYCYzJCc81nqxE7ElhGVCBJYfA5lGEM%2F94VyzMKSTvtkGOpYBzH33%2FBG99lBqI0LHpnbzQoFRcTiSwqPFAbxX8jqhevwrGpQLC1UtelXIU%2FSCe9bB24kUjlujOiu3JtxKci%2FjuItyHeoa0ZfOyaArguzavN5s%2FsU5GX94LKRFAFNXnGqr8y1BaVx6INpaiRDVolnLIkKgdT%2BPnVSmjpzGjOjI4%2Fd5946bnrVrtHJ%2B46cWDlEm04OJk4py&X-Amz-Signature=b29a360cf59c24f417f51f3fb6c567ae8a860a0bd54b8227b376d16962cb28bd&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=2f60b9c7ce8a59a2&x-notion-source=api)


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
