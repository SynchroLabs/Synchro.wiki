## View

    exports.View = { ... };

## InitializeView

    exports.InitializeView(context, session, viewModel, view, metrics, isViewMetricUpdate)

## InitializeViewModel

    exports.InitializeViewModel(context, session, params, state)

## LoadViewModel

    exports.LoadViewModel(context, session, viewModel)

## OnViewMetricsChange

    exports.OnViewMetricsChange(context, session, viewModel, metrics)

## OnViewModelChange

    exports.OnViewModelChange(context, session, viewModel, source, changes)

## OnBack

    exports.OnBack(context, session, viewModel)

## Commands

    exports.Commands =
    {
        sampleCmd: function(context, session,  viewModel, params)
    }

