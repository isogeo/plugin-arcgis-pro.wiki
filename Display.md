# Display

Display is particular, that's why it's important that I explain you how it works in a section. Operation comes from Isogeo ArcMap AddIn. I found it interesting, to I keep the base (logic), and redo the packaging (mediator etc.) :
  - Step 1 :
    - User select an item from filter (for example dataset inside Resource types)
    - This filter will run one of the 3 RestFunctions's method (resetData, loadData, reloadData)
  - Step 2 :
    - RestFunctions will get query, box etc from filters and MapFunctions
    - It will ask a request to Isogeo API with theses parameters
    - It notify subscribers with different notifications : results, information, etc.
  - Step 3 :
    - Components receive theses notifications, and refresh their visuals in consequence
      - For example, Search button will change the total result items displayed
      - Other example : Quick Search viewModel will compare all quick searches saved, and try to find the same as results from API responses
        - If it find it, it will display it in its filter displayed
        - For this reason, it's possible, although you didn't select a quick search, that it will be displayed if it correspond to current search
          - Bonus !
