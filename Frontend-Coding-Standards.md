Using React and Typescript

With the React App, all routing is done in App.tsx using the `<Router>` component.
```
// App contains routes to display all appropriate pages. Restricting content in App.tsx
	// reduces clutter.
	return (
		<Provider store={store}>
			<div className="App">
				<Router>
					<Routes>
						<Route path="/" element={<Home />} />
						<Route path="/About" element={<AboutPage />} />
						<Route path="/Features" element={<FeaturePage />} />
						<Route
							path="/dashboard"
							element={<Dashboard item={item || 'dashboard'} />}
						/>
						<Route path="/stockDash/:symbol" element={<StockDash />} />
						<Route
							path="/dashboard/tradeHistory"
							element={<TradeHistory item={item || 'tradeHistory'} />}
						/>
                                                ...
```

Functional components are preferred to making a class extend `React.Component`. Below is an example of a functional component with no props:
```
/**
 * loading.tsx
 * Loading screen
 */

import React, { ReactElement } from 'react';
import './loaders.css';

export default function LoadingAnimation(): ReactElement {
	return (
		<div className="loadingContainer">
			<p className="loadingMessage">Loading...</p>
			<div className="progress-bar">
				<div className="progress-bar-value"></div>
			</div>
		</div>
	);
}
```

Indicate the ReactElement return type of the functional component. If using redux props, add these to a custom prop type defined above the component.
```

type BuySellProps = {
	item: Tradeable;
	type: 'buy' | 'sell';
} & WithUserProfileLoaderProps;

/**
 * This is the Buy-Sell pop up component. ...
 * */
function BuySellPopup(props: BuySellProps): ReactElement<BuySellProps> {
    ...
```

If making a non-static component with multiple possible content states, use the following format to control the returned component.
```
return (
		<>
			{!submitted ? (
				<div className="sellContainer">
					...
				</div>
			) : !completed ? (
				<p>Performing transaction...</p>
			) : (
				<TransactionCompletePop
					buy={props.type === 'buy' ? 1 : 0}
					numStock={quantity}
					stockPrice={price}
					stockSymbol={props.item?.symbol}
				/>
			)}
		</>
	);
```