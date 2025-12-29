<script lang="ts">
	import CartSummary from '$lib/components/custom/billing/CartSummary.svelte';
	import { globalCart } from '$lib/stores/cart.svelte';
// Store import kar
	import BillSummaryPopover from '$lib/components/custom/billing/BillSummaryPopover.svelte';
	import BookingDetailInputForm from '$lib/components/custom/billing/BookingDetailInputForm.svelte';
	import CustomerForm from '$lib/components/custom/billing/CustomerForm.svelte';
	import { Button } from '$lib/components/ui/button';
	import * as Card from '$lib/components/ui/card';
	import * as Sheet from '$lib/components/ui/sheet';
	import { IndianRupeeIcon, ShoppingCart } from '@lucide/svelte';

	let isCartOpen = $state(false);

	// Single responsibility function for confirmation
	function handleConfirm() {
		if (globalCart.items.length === 0) return;
		console.log('Confirming order for amount:', globalCart.totalPrice);
	}
</script>

<div class="flex h-full w-full flex-col gap-2 p-2 pb-24 md:pb-2 overflow-hidden">
	<div class="grid flex-1 grid-cols-1 gap-2 overflow-hidden md:grid-cols-4 min-h-0">
		<div class="hidden md:flex flex-col h-full overflow-hidden col-span-1">
			<CartSummary />
		</div>

		<div class="flex flex-col gap-2 overflow-hidden md:col-span-3 h-full min-h-0">
			<CustomerForm />
			<BookingDetailInputForm />

			<Card.Root class="bg-white mt-auto">
				<Card.Content class="flex w-full justify-between items-center p-2 md:p-3">
					<div class="flex flex-wrap gap-2 md:gap-4 items-center">
						<BillSummaryPopover />
						
						<div class="flex items-center font-bold text-sm md:text-lg">
							<IndianRupeeIcon class="size-3.5 md:size-5" />
							<span>{globalCart.totalPrice.toLocaleString('en-IN')}</span>
						</div>
					</div>

					<div class="hidden md:block">
						<Button onclick={handleConfirm} size="sm" class="md:size-default">
							Confirm Order
						</Button>
					</div>
				</Card.Content>
			</Card.Root>
		</div>
	</div>
</div>

<div class="fixed bottom-0 left-0 right-0 z-50 border-t bg-white p-4 md:hidden shadow-lg">
	<div class="flex items-center gap-4">
		<Sheet.Root bind:open={isCartOpen}>
			<Sheet.Trigger>
				<Button variant="outline" size="icon" class="relative h-12 w-12 shrink-0">
					<ShoppingCart class="h-5 w-5" />
					{#if globalCart.totalItemsCount > 0}
						<span
							class="absolute -right-2 -top-2 h-5 w-5 bg-destructive text-white rounded-full text-[10px] flex items-center justify-center"
						>
							{globalCart.totalItemsCount}
						</span>
					{/if}
				</Button>
			</Sheet.Trigger>
			<Sheet.Content side="bottom" class="flex flex-col h-[85vh] p-0">
				<div class="flex-1 overflow-hidden p-4">
					<CartSummary />
				</div>
			</Sheet.Content>
		</Sheet.Root>

		<Button onclick={handleConfirm} size="lg" class="flex-1 text-base font-medium">
			Pay & Confirm (₹{globalCart.totalPrice})
		</Button>
	</div>
</div>
