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

![New_Note.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fc30da06-f738-4c2c-a16f-77a084f018eb/New_Note.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667ULW46OF%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T205007Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEF0aCXVzLXdlc3QtMiJHMEUCIQCrNl%2FHypspIN5NqCw1x06f3cLFgGyDM0E5HhcSd5oqXQIgQiyHUUmGraTwnKBT0jAse15dh1OScFkghzwk44L7dFwq%2FwMIJRAAGgw2Mzc0MjMxODM4MDUiDOht8RSw%2BlD0wsKM4ircAx0IYZYXyhCsKvzP37jSzG08sg%2FpToO3V0Okm40CjweZp03bxMMNehcshdv51jwkmH7y8YT8T5SJ%2FbzGRsBxVlWpjp7T9gUowMCyxjvLvTW8ULER3JSyeK3FoK%2FGzhv5V%2FBFPmBZLa1NKAJbQ497BXg%2BzJ5Hc1eh0gjsAxEVLmoIiWljCLopkbmZ8ZbXNfYdf7NvPza%2B3xPecIC20BDhkd8bVlznlAdH4Psgfo6fRvVUGUdboKlxglwDukLi0v68GkOvIviYcL2V5REkw%2BSK0j46Kdh9QZBu6%2BHfVzzUNL7XfLI4jYJ%2FXzcK1hAL3g%2BQglsuIKeLjbMYnxgWFYQA%2BO7l5ezc%2B%2Fxv85Jwh3swTQ9kpklrtMmUnn4TBuyza8%2FTIVtyJU%2Ba1lMMnUZJdATKezxm2lGEIdrZ4sSwH%2F2gcBUnoaKUTuZVwFbzNVWNOFFuTb%2FTgdRrTF4TnB%2FRz4QD%2B8IWGbyywvqOM3bMmh%2FMHu2BCz2bCwKUHbNIBpuXhvwKDIRaeQY%2F%2FliUGEqy6%2F%2B7nXDL%2Bwtw%2BrUTae8nGvpTvRR4I8uuRBPFigTmM27gn9BaTxp8N%2BLLL5dotzC6SDEZXheJOkUZVmp49BkgWrwcw2s%2FC0%2BWfiZaECoKHtnxMM21t9gGOqUB1c6KM9FzeerN%2BOyrFZ61R850dEj%2BKG1jx0e%2BY92zFG7l0Ojoid6wnj6syk03O%2FrVn66ik%2Bc8Ha9i4gALLqQ75XuGtFiUWEo0Vi%2BL8nipwv0eMIX8h2RREf9EUUHR6xcwCiWhJA69b4fWAPO21psWuOAfcg6%2FboeXnY2G0pePcTsYIzjs%2Fh%2BkBx0j3KCiJ7i4SHWYKFvocYQKdgDNCX1a%2FSpwAx9t&X-Amz-Signature=a1a55715a7ee404f6ed27075bc34ccaecdec44de1f9c286775866364a9b17e5c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5016.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/10332961-23e6-45c8-ac92-2ca0f365732b/IMG_5016.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667ULW46OF%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T205007Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEF0aCXVzLXdlc3QtMiJHMEUCIQCrNl%2FHypspIN5NqCw1x06f3cLFgGyDM0E5HhcSd5oqXQIgQiyHUUmGraTwnKBT0jAse15dh1OScFkghzwk44L7dFwq%2FwMIJRAAGgw2Mzc0MjMxODM4MDUiDOht8RSw%2BlD0wsKM4ircAx0IYZYXyhCsKvzP37jSzG08sg%2FpToO3V0Okm40CjweZp03bxMMNehcshdv51jwkmH7y8YT8T5SJ%2FbzGRsBxVlWpjp7T9gUowMCyxjvLvTW8ULER3JSyeK3FoK%2FGzhv5V%2FBFPmBZLa1NKAJbQ497BXg%2BzJ5Hc1eh0gjsAxEVLmoIiWljCLopkbmZ8ZbXNfYdf7NvPza%2B3xPecIC20BDhkd8bVlznlAdH4Psgfo6fRvVUGUdboKlxglwDukLi0v68GkOvIviYcL2V5REkw%2BSK0j46Kdh9QZBu6%2BHfVzzUNL7XfLI4jYJ%2FXzcK1hAL3g%2BQglsuIKeLjbMYnxgWFYQA%2BO7l5ezc%2B%2Fxv85Jwh3swTQ9kpklrtMmUnn4TBuyza8%2FTIVtyJU%2Ba1lMMnUZJdATKezxm2lGEIdrZ4sSwH%2F2gcBUnoaKUTuZVwFbzNVWNOFFuTb%2FTgdRrTF4TnB%2FRz4QD%2B8IWGbyywvqOM3bMmh%2FMHu2BCz2bCwKUHbNIBpuXhvwKDIRaeQY%2F%2FliUGEqy6%2F%2B7nXDL%2Bwtw%2BrUTae8nGvpTvRR4I8uuRBPFigTmM27gn9BaTxp8N%2BLLL5dotzC6SDEZXheJOkUZVmp49BkgWrwcw2s%2FC0%2BWfiZaECoKHtnxMM21t9gGOqUB1c6KM9FzeerN%2BOyrFZ61R850dEj%2BKG1jx0e%2BY92zFG7l0Ojoid6wnj6syk03O%2FrVn66ik%2Bc8Ha9i4gALLqQ75XuGtFiUWEo0Vi%2BL8nipwv0eMIX8h2RREf9EUUHR6xcwCiWhJA69b4fWAPO21psWuOAfcg6%2FboeXnY2G0pePcTsYIzjs%2Fh%2BkBx0j3KCiJ7i4SHWYKFvocYQKdgDNCX1a%2FSpwAx9t&X-Amz-Signature=88293b0ad51f13b16c71a305019eabf2d79a982cda11a6ea8a7e1ff239922f09&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5018.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/71d60d4b-b1fd-4980-ad3c-eb689eca2606/IMG_5018.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667ULW46OF%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T205007Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEF0aCXVzLXdlc3QtMiJHMEUCIQCrNl%2FHypspIN5NqCw1x06f3cLFgGyDM0E5HhcSd5oqXQIgQiyHUUmGraTwnKBT0jAse15dh1OScFkghzwk44L7dFwq%2FwMIJRAAGgw2Mzc0MjMxODM4MDUiDOht8RSw%2BlD0wsKM4ircAx0IYZYXyhCsKvzP37jSzG08sg%2FpToO3V0Okm40CjweZp03bxMMNehcshdv51jwkmH7y8YT8T5SJ%2FbzGRsBxVlWpjp7T9gUowMCyxjvLvTW8ULER3JSyeK3FoK%2FGzhv5V%2FBFPmBZLa1NKAJbQ497BXg%2BzJ5Hc1eh0gjsAxEVLmoIiWljCLopkbmZ8ZbXNfYdf7NvPza%2B3xPecIC20BDhkd8bVlznlAdH4Psgfo6fRvVUGUdboKlxglwDukLi0v68GkOvIviYcL2V5REkw%2BSK0j46Kdh9QZBu6%2BHfVzzUNL7XfLI4jYJ%2FXzcK1hAL3g%2BQglsuIKeLjbMYnxgWFYQA%2BO7l5ezc%2B%2Fxv85Jwh3swTQ9kpklrtMmUnn4TBuyza8%2FTIVtyJU%2Ba1lMMnUZJdATKezxm2lGEIdrZ4sSwH%2F2gcBUnoaKUTuZVwFbzNVWNOFFuTb%2FTgdRrTF4TnB%2FRz4QD%2B8IWGbyywvqOM3bMmh%2FMHu2BCz2bCwKUHbNIBpuXhvwKDIRaeQY%2F%2FliUGEqy6%2F%2B7nXDL%2Bwtw%2BrUTae8nGvpTvRR4I8uuRBPFigTmM27gn9BaTxp8N%2BLLL5dotzC6SDEZXheJOkUZVmp49BkgWrwcw2s%2FC0%2BWfiZaECoKHtnxMM21t9gGOqUB1c6KM9FzeerN%2BOyrFZ61R850dEj%2BKG1jx0e%2BY92zFG7l0Ojoid6wnj6syk03O%2FrVn66ik%2Bc8Ha9i4gALLqQ75XuGtFiUWEo0Vi%2BL8nipwv0eMIX8h2RREf9EUUHR6xcwCiWhJA69b4fWAPO21psWuOAfcg6%2FboeXnY2G0pePcTsYIzjs%2Fh%2BkBx0j3KCiJ7i4SHWYKFvocYQKdgDNCX1a%2FSpwAx9t&X-Amz-Signature=13d34b507cf7f569dea8a745a96c6517ecb5faf81c901f5158dd9410f429362f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![e0b602d1-e284-4d12-9f97-9c0da6b269fd.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/04534d47-52bd-41da-b25a-3ee7ec40f969/e0b602d1-e284-4d12-9f97-9c0da6b269fd.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46673HVWS52%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T205007Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEF0aCXVzLXdlc3QtMiJHMEUCICZaLk2rwJl4BOwKtD4Fg%2B4EnXiK91lXkxHFYuoJsAqGAiEAy%2BzzH9CK1SB7USR3%2FpOVIaZXBvlLFwEtugtFTtYlgdsq%2FwMIJRAAGgw2Mzc0MjMxODM4MDUiDHZvjIXqHFQtti%2BtqircAydZfHNbHkfHE1eXvVcabfU1olPJFplhSAZT8uYgN3naxNdw7CjdZNdRCXvNCEc%2FFgJU14cGBLCsnDRf29mJICQAmrwlRj9CfJRtkQqFOAShlXakqcawzah20ZrVdoL6cLXvSrtOJKDfQwHeFveU0KlLMxxSfUP9nMaDUxj6uWjRoLf7j8ISrDejsm9rw8O8aTrIgYBOoFF%2FxQEfsiqANnoejbsWzjQIK5SeMqgtibk%2B4E4m05v%2F7oet8%2BBljEVOU4HD4XqknCpUGOtSsQbJjOtjvI%2F20%2BucoKe8HkC0MvEktw85YOCcgTqbJ6jWQVZA7XENh5gppbwq6QTJw%2BgELikJWM8xD2uShZBjHD67qtahBp9kwLlhcuOjrGRKnI9bZGt40Lm0QFhiLf038vAWAIxgBnDamy9gQjGH8QrRFn29X7NTh22BEbKhUu3DC2jAn8BEAHNgn3KU43IWePGGGwVg4OomMjpvtLlrPYJNuC87u3XI5NR6XtzBWyvWv8F3JsL9p%2B6UcmaSCXQ8OCrgIWbBgITlkLVIHgis3WeBX8yqS1aaBZsjH%2BMbPecJfmCy1%2FqvE1%2FYVKGAA2uwswqGGgUwtT6If2QbOLYgCBhRUOejNrS0RDj%2BZX3BmBJtMM%2B0t9gGOqUBvu%2FmeKae9ZbN32LWh7eFhQjC7SMB6a3yRDi8k2PguWJCKel8Y%2BiuR%2FYOHPym7tVuMtp4nk3f%2BY0vMT88bOnd9q2Z92yavh5sv81YYxYMhrr7KUPCv1eVR6qjU83wvQoRFrSPJWXAdeQM7FYaRJIyV4hbHOWQ3GhPNUMO%2FfdooiD8edMGu4uizMyHG0MW%2BvW5826%2FgBkM8Fg1H1V%2FpjwY0suCXNWK&X-Amz-Signature=d9ceba9f486c267676dc91fd97d8db7154b501e2518fde95013e48e6da7a089b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5017.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/d394bc01-d8d5-4fb8-9a76-ab7046fd24f6/IMG_5017.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46673HVWS52%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T205007Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEF0aCXVzLXdlc3QtMiJHMEUCICZaLk2rwJl4BOwKtD4Fg%2B4EnXiK91lXkxHFYuoJsAqGAiEAy%2BzzH9CK1SB7USR3%2FpOVIaZXBvlLFwEtugtFTtYlgdsq%2FwMIJRAAGgw2Mzc0MjMxODM4MDUiDHZvjIXqHFQtti%2BtqircAydZfHNbHkfHE1eXvVcabfU1olPJFplhSAZT8uYgN3naxNdw7CjdZNdRCXvNCEc%2FFgJU14cGBLCsnDRf29mJICQAmrwlRj9CfJRtkQqFOAShlXakqcawzah20ZrVdoL6cLXvSrtOJKDfQwHeFveU0KlLMxxSfUP9nMaDUxj6uWjRoLf7j8ISrDejsm9rw8O8aTrIgYBOoFF%2FxQEfsiqANnoejbsWzjQIK5SeMqgtibk%2B4E4m05v%2F7oet8%2BBljEVOU4HD4XqknCpUGOtSsQbJjOtjvI%2F20%2BucoKe8HkC0MvEktw85YOCcgTqbJ6jWQVZA7XENh5gppbwq6QTJw%2BgELikJWM8xD2uShZBjHD67qtahBp9kwLlhcuOjrGRKnI9bZGt40Lm0QFhiLf038vAWAIxgBnDamy9gQjGH8QrRFn29X7NTh22BEbKhUu3DC2jAn8BEAHNgn3KU43IWePGGGwVg4OomMjpvtLlrPYJNuC87u3XI5NR6XtzBWyvWv8F3JsL9p%2B6UcmaSCXQ8OCrgIWbBgITlkLVIHgis3WeBX8yqS1aaBZsjH%2BMbPecJfmCy1%2FqvE1%2FYVKGAA2uwswqGGgUwtT6If2QbOLYgCBhRUOejNrS0RDj%2BZX3BmBJtMM%2B0t9gGOqUBvu%2FmeKae9ZbN32LWh7eFhQjC7SMB6a3yRDi8k2PguWJCKel8Y%2BiuR%2FYOHPym7tVuMtp4nk3f%2BY0vMT88bOnd9q2Z92yavh5sv81YYxYMhrr7KUPCv1eVR6qjU83wvQoRFrSPJWXAdeQM7FYaRJIyV4hbHOWQ3GhPNUMO%2FfdooiD8edMGu4uizMyHG0MW%2BvW5826%2FgBkM8Fg1H1V%2FpjwY0suCXNWK&X-Amz-Signature=06ac51ee81971812409606a911913b18c41bcb97d82dbfe5ab22100669efa9e7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5019.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/fbaaf07e-b836-4861-b202-a74ed548abb8/IMG_5019.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46673HVWS52%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T205007Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEF0aCXVzLXdlc3QtMiJHMEUCICZaLk2rwJl4BOwKtD4Fg%2B4EnXiK91lXkxHFYuoJsAqGAiEAy%2BzzH9CK1SB7USR3%2FpOVIaZXBvlLFwEtugtFTtYlgdsq%2FwMIJRAAGgw2Mzc0MjMxODM4MDUiDHZvjIXqHFQtti%2BtqircAydZfHNbHkfHE1eXvVcabfU1olPJFplhSAZT8uYgN3naxNdw7CjdZNdRCXvNCEc%2FFgJU14cGBLCsnDRf29mJICQAmrwlRj9CfJRtkQqFOAShlXakqcawzah20ZrVdoL6cLXvSrtOJKDfQwHeFveU0KlLMxxSfUP9nMaDUxj6uWjRoLf7j8ISrDejsm9rw8O8aTrIgYBOoFF%2FxQEfsiqANnoejbsWzjQIK5SeMqgtibk%2B4E4m05v%2F7oet8%2BBljEVOU4HD4XqknCpUGOtSsQbJjOtjvI%2F20%2BucoKe8HkC0MvEktw85YOCcgTqbJ6jWQVZA7XENh5gppbwq6QTJw%2BgELikJWM8xD2uShZBjHD67qtahBp9kwLlhcuOjrGRKnI9bZGt40Lm0QFhiLf038vAWAIxgBnDamy9gQjGH8QrRFn29X7NTh22BEbKhUu3DC2jAn8BEAHNgn3KU43IWePGGGwVg4OomMjpvtLlrPYJNuC87u3XI5NR6XtzBWyvWv8F3JsL9p%2B6UcmaSCXQ8OCrgIWbBgITlkLVIHgis3WeBX8yqS1aaBZsjH%2BMbPecJfmCy1%2FqvE1%2FYVKGAA2uwswqGGgUwtT6If2QbOLYgCBhRUOejNrS0RDj%2BZX3BmBJtMM%2B0t9gGOqUBvu%2FmeKae9ZbN32LWh7eFhQjC7SMB6a3yRDi8k2PguWJCKel8Y%2BiuR%2FYOHPym7tVuMtp4nk3f%2BY0vMT88bOnd9q2Z92yavh5sv81YYxYMhrr7KUPCv1eVR6qjU83wvQoRFrSPJWXAdeQM7FYaRJIyV4hbHOWQ3GhPNUMO%2FfdooiD8edMGu4uizMyHG0MW%2BvW5826%2FgBkM8Fg1H1V%2FpjwY0suCXNWK&X-Amz-Signature=a6454de8afa0c5939e4e398e117c68bf9e60032b81d8b41c51987fd8575d447c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/800820a1-f0c0-432c-bc83-8a0f01a31eb4/43c3841b-fa5a-4655-ba7c-2eba69ca20e4.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46673HVWS52%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T205007Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEF0aCXVzLXdlc3QtMiJHMEUCICZaLk2rwJl4BOwKtD4Fg%2B4EnXiK91lXkxHFYuoJsAqGAiEAy%2BzzH9CK1SB7USR3%2FpOVIaZXBvlLFwEtugtFTtYlgdsq%2FwMIJRAAGgw2Mzc0MjMxODM4MDUiDHZvjIXqHFQtti%2BtqircAydZfHNbHkfHE1eXvVcabfU1olPJFplhSAZT8uYgN3naxNdw7CjdZNdRCXvNCEc%2FFgJU14cGBLCsnDRf29mJICQAmrwlRj9CfJRtkQqFOAShlXakqcawzah20ZrVdoL6cLXvSrtOJKDfQwHeFveU0KlLMxxSfUP9nMaDUxj6uWjRoLf7j8ISrDejsm9rw8O8aTrIgYBOoFF%2FxQEfsiqANnoejbsWzjQIK5SeMqgtibk%2B4E4m05v%2F7oet8%2BBljEVOU4HD4XqknCpUGOtSsQbJjOtjvI%2F20%2BucoKe8HkC0MvEktw85YOCcgTqbJ6jWQVZA7XENh5gppbwq6QTJw%2BgELikJWM8xD2uShZBjHD67qtahBp9kwLlhcuOjrGRKnI9bZGt40Lm0QFhiLf038vAWAIxgBnDamy9gQjGH8QrRFn29X7NTh22BEbKhUu3DC2jAn8BEAHNgn3KU43IWePGGGwVg4OomMjpvtLlrPYJNuC87u3XI5NR6XtzBWyvWv8F3JsL9p%2B6UcmaSCXQ8OCrgIWbBgITlkLVIHgis3WeBX8yqS1aaBZsjH%2BMbPecJfmCy1%2FqvE1%2FYVKGAA2uwswqGGgUwtT6If2QbOLYgCBhRUOejNrS0RDj%2BZX3BmBJtMM%2B0t9gGOqUBvu%2FmeKae9ZbN32LWh7eFhQjC7SMB6a3yRDi8k2PguWJCKel8Y%2BiuR%2FYOHPym7tVuMtp4nk3f%2BY0vMT88bOnd9q2Z92yavh5sv81YYxYMhrr7KUPCv1eVR6qjU83wvQoRFrSPJWXAdeQM7FYaRJIyV4hbHOWQ3GhPNUMO%2FfdooiD8edMGu4uizMyHG0MW%2BvW5826%2FgBkM8Fg1H1V%2FpjwY0suCXNWK&X-Amz-Signature=6a4ae5c8b29e180edeefd3fdbee775e4b27519d1d84d5a2274041d6c872fa496&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


</details>

<details>
<summary>[Subset Sum Problem ](https://www.geeksforgeeks.org/problems/subset-sum-problem-1611555638/1)- Given an array, return true if a subset exists whose total is equal to target S</summary>
- How is this same as 0/1 Knapsack?  We are trying to include/exclude such that the sum adds up to W as in 0/1 knapsack

![Him_in_hon.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/69a1c905-9003-4298-b76e-e9be5f918415/Him_in_hon.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SKO56C7K%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T205007Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFwaCXVzLXdlc3QtMiJIMEYCIQCTZzBctLtR8Z4zoDiUlBzHkH8ak6gBD2HRin4H%2BY%2BbOgIhAMqq764rC%2F1XWa%2FwIXGQJr9b90e37NN%2FiBvPnwY3lxeOKv8DCCUQABoMNjM3NDIzMTgzODA1Igx0D6qgiiCpYVijvJ8q3AO%2Fy%2BzJX2%2BxJr4MQjUkM94xI%2BTdKe7wU6O%2Fbq3%2FWze2I7bJqMRAY31rCAo7pKYboMmR%2FEuZIwiRa5h8hrnBa9341MRG6a%2Fe5KMrumVHmkjpTI7cZm%2Bc1vrULg%2FIQSa8Zp3vjRS1BQ3lORt%2BsLcYbnqqvbixBPzTH0mXcyhDzOH3tgy%2BY%2F1LJmfZMs3AGBLkS88Tm%2B85wZX%2BZ3LWFVohXeVyIlTAV22WJYdhKB8HSE%2FjH0eo9RDsG0VVhUNpSogvX4SsOr%2FnM%2FSC1V30bdsK33tfCVad7F8SoH4Y%2BPaYtZEd2GhQA3RS2dZVn5S%2FGZCzBZaaH1VoIQf0SugSWggRUkeghmsVgVsPokTf29cS0mJJ44Ed5mOzglBwdVfeLvXBGQIVQbYS%2FBYwbPb2D%2BQmwf6%2FqbExXW%2BMBTr%2FQeMDCPtPLWOhUclN%2BPVE1%2F%2BizN2p1KXvjwVUNh3UV%2F3oTH78FJvFSPZfWQYRV1mfGXyQNepuEei6RUm9qb6Jhqdo4hCqU7ZQCx8GM7hi3GnqQc3rfwKr7yjWqNlpkzBYz1jPDtGI38aRD8uo3ripIuh4IlTW%2F1MaPmAiZgp%2BuiZPsoUSVQgrdrRLAfPe1cz4miOoXW0umhJ1BdL%2FzsNjJSemDzC9s7fYBjqkAfopgDKha1aUjSYWI3zbo4Is95dL%2F0WeAWjz0BxGMt58L7Q386VVfTTN%2FVS1cOWh30%2BkWyCOW%2FO9ajfa4Zsrtkzd2NLGcFWOnajpPHsOj8D3k%2FDFckRV1W%2BjiTaMnl3xKOICCAMQt%2FpKbFojrh8yw1%2FM0npl%2F35yjqblkO6r8RiWChmgSEQHg3iHRgLCOr5DdPC0GF4stIE61zpaK9E2J5m7KizR&X-Amz-Signature=c8aa4211a9401876529905e32f0a3301ec9f95e72a90f7671fcfbcbd3a957b7f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![Sp_2_-_This_antil_the_matrix.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/dcaa4dc5-a991-44bb-b59e-488af2f5ba03/Sp_2_-_This_antil_the_matrix.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QX7M7I4E%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T205008Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEF0aCXVzLXdlc3QtMiJIMEYCIQDyN7GSS6XJT9zKFhFWweym0pTwvbtoz0xxopAXYv9KcwIhAJjhtfWt8m9mgfge70maPJHg%2FELEFaCD0KlxXAmtDCtTKv8DCCUQABoMNjM3NDIzMTgzODA1IgzhHDngnsMXhIbCyJsq3AMKYS3oFoptc%2F1t3UntkvqNwWCiVa7iN8uXXiY%2BBLx16px3quKW3WGWoPbDpapn689aL1%2FJ8KJYYVDlBQICcKiD2dYb3qNRyqxgj5VyGCIrbIRWrIJxmxT0Nk%2BC3qVeC2MjllKlz750ZH1Th03L4A%2F%2BPgEMfSe72ekYhbpVIIg%2BJKHcRZOzF%2FO0auwgB8%2BpbG7cQKNkhKaF%2B8GQGPMjQkDC%2BYywo4ATIt5PRQZ1%2B3zFgC9fd7EGi%2Bb5lNnUdrWZB05TIcAvH0AQQBcvnDqhZbHTYjZJQr2T3x1Py6Q%2BcDHotLglnLGXJuMsL3yRr%2Bljrkdrxokm1fUP5eqfq90Q%2FfpOyww1mwvRa7UfAqtmEr1Or31bXmKjTUzWiJPbDRDsI4gmXdGgTB3Vw7PP1K%2F9AMNO6isqhO1mfRSCt50XL9kA3Fd0Qavjy7bnkuW75ZW4nabB2FOTD3Tcj%2BM7pUOs1hlu1dcVA4wwfl68mz1m5vqmVutZQdHDISzblxW%2B9xCMlL7XcYwg8YW4rOEMqxUiyyCi1qcHVaFi559VwGJ8MNNmwj6TA1zQLoSA9HPo9MgENJo1fqjZ1fmF28J%2B6I9uuV24Qk3xMbYIUlA4u1O5TqcbVxVbt0x%2Bhwwl8sen3jDytbfYBjqkAfgIuYm5MNC%2FcFm9C6fyjq8MVns%2BMSuupd66aJZ9V8LZ4Q7KFzhJOMYHoPAntT4fG0NhaEtvvTQyZk55j%2FnzoZn3RcXTMazMMQWGwNK2p28z82eLg9KmtOflTLdi1N8ZjOtJxGYRPFzIyT60vRGaRqII%2Bq0NAzhg64XpKBaPVxpNcLNf96j1JUVvFHfmhJ549sAjKiIG2fPUMFUCP8%2BWJ8CmCO8M&X-Amz-Signature=635d991b9bc3de865ac9da0bf74667b0f8e408a1ecc858a96933e975bf5631fc&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![IMG_5023.heic](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7807fc3-a9be-4666-affe-dcc8d60ec207/09ac20c0-ad69-4872-b088-54dbf4149c88/IMG_5023.heic?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QX7M7I4E%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T205008Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEF0aCXVzLXdlc3QtMiJIMEYCIQDyN7GSS6XJT9zKFhFWweym0pTwvbtoz0xxopAXYv9KcwIhAJjhtfWt8m9mgfge70maPJHg%2FELEFaCD0KlxXAmtDCtTKv8DCCUQABoMNjM3NDIzMTgzODA1IgzhHDngnsMXhIbCyJsq3AMKYS3oFoptc%2F1t3UntkvqNwWCiVa7iN8uXXiY%2BBLx16px3quKW3WGWoPbDpapn689aL1%2FJ8KJYYVDlBQICcKiD2dYb3qNRyqxgj5VyGCIrbIRWrIJxmxT0Nk%2BC3qVeC2MjllKlz750ZH1Th03L4A%2F%2BPgEMfSe72ekYhbpVIIg%2BJKHcRZOzF%2FO0auwgB8%2BpbG7cQKNkhKaF%2B8GQGPMjQkDC%2BYywo4ATIt5PRQZ1%2B3zFgC9fd7EGi%2Bb5lNnUdrWZB05TIcAvH0AQQBcvnDqhZbHTYjZJQr2T3x1Py6Q%2BcDHotLglnLGXJuMsL3yRr%2Bljrkdrxokm1fUP5eqfq90Q%2FfpOyww1mwvRa7UfAqtmEr1Or31bXmKjTUzWiJPbDRDsI4gmXdGgTB3Vw7PP1K%2F9AMNO6isqhO1mfRSCt50XL9kA3Fd0Qavjy7bnkuW75ZW4nabB2FOTD3Tcj%2BM7pUOs1hlu1dcVA4wwfl68mz1m5vqmVutZQdHDISzblxW%2B9xCMlL7XcYwg8YW4rOEMqxUiyyCi1qcHVaFi559VwGJ8MNNmwj6TA1zQLoSA9HPo9MgENJo1fqjZ1fmF28J%2B6I9uuV24Qk3xMbYIUlA4u1O5TqcbVxVbt0x%2Bhwwl8sen3jDytbfYBjqkAfgIuYm5MNC%2FcFm9C6fyjq8MVns%2BMSuupd66aJZ9V8LZ4Q7KFzhJOMYHoPAntT4fG0NhaEtvvTQyZk55j%2FnzoZn3RcXTMazMMQWGwNK2p28z82eLg9KmtOflTLdi1N8ZjOtJxGYRPFzIyT60vRGaRqII%2Bq0NAzhg64XpKBaPVxpNcLNf96j1JUVvFHfmhJ549sAjKiIG2fPUMFUCP8%2BWJ8CmCO8M&X-Amz-Signature=a3b7feac17a53859be5520d0b335ab26ed1a203bdfdf117b936651fc3ecaa4de&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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
