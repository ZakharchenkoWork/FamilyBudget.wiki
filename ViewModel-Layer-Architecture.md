ViewModels can recieve only UseCases or Paging Sources as parameters injected by DI

If we need to notify, or navigate to other screen then those outgoing callbacks from ViewModel should be a lambda.<br>
`var onCalendarRequested: (fromDate: String, toDate: String) -> Unit = { _, _ ->}`

If we need to recieve data from other screen it should be done by public method call<br>
`fun onDateRangeChanged(fromDate: String, toDate: String) {}`

ViewModel should contain StateFlow to keep and present UI State<br>
_`//State with getter for easier access to state object`_<br>
`private val state: SpendingsState`<br>
`     get() = _stateFlow.value`<br>
_`//private StateFlow with initialization of lambdas which by method reference (private methods of ViewModel)`_<br>
`private val _stateFlow = MutableStateFlow(SpendingsState(`<br>
`        onPlannedSwitched = ::onPlannedSwitched,`<br>
`    ))`<br>
_`//public StateFlow to .collectAsState() in UI Layer`_<br>
`val stateFlow = _stateFlow.asStateFlow()`<br>

All initial data loading should be done inside `init{}`, if it should be reused at some point we create  `private fun reloadData()` and call it inside init block

ViewModel file should contain a State class, containing all objects and lambdas required by UI 