<script lang="ts">
	import * as Card from '$lib/components/ui/card';
	import { globalCart } from '$lib/stores/cart.svelte';
	import { IndianRupeeIcon } from '@lucide/svelte';
</script>

<Card.Root class="h-full flex flex-col min-h-0 gap-2 overflow-hidden bg-white">
	<Card.Header class="p-4 shrink-0 border-b [.border-b]:py-4 flex justify-between bg-slate-50">
		<h3 class="text-sm font-semibold">Cart Items</h3>
		<span class="text-xs text-muted-foreground">
			{globalCart.totalItemsCount}
			{globalCart.totalItemsCount === 1 ? 'item' : 'items'}
		</span>
	</Card.Header>
	<Card.Content class="p-4 flex-1 overflow-y-auto scrollbar-hide">
		{#if globalCart.items.length === 0}
			<div class="flex flex-col items-center justify-center h-full text-muted-foreground p-4">
				<p class="text-sm">No Items!</p>
			</div>
		{:else}
			<div class="flex flex-col divide-y">
				{#each globalCart.items as item (item.product.id)}
					<div class="group flex items-center gap-3 p-3 hover:bg-slate-50 transition-colors">
						<div class="flex-1 space-y-1">
							<p class="text-sm font-medium leading-none truncate max-w-45">
								{item.product.name}
							</p>
							<p class="text-xs text-muted-foreground">
								₹{item.unitPrice} / unit
							</p>
						</div>

						<div class="flex items-center border rounded-md bg-white">
							<button
								class="px-2 py-1 text-xs hover:bg-slate-100 disabled:opacity-50"
								onclick={() => globalCart.decrease(item.product.id)}
							>
								-
							</button>

							<span class="text-xs font-mono px-2 min-w-5 text-center">
								{item.quantity}
							</span>

							<button
								class="px-2 py-1 text-xs hover:bg-slate-100"
								onclick={() => globalCart.add(item.product)}
							>
								+
							</button>
						</div>
					</div>
				{/each}
			</div>
		{/if}
	</Card.Content>
	<Card.Footer class="p-4 shrink-0 border-t [.border-t]:py-4 bg-slate-50">
		<div class="flex w-full justify-between text-sm items-center">
			<span class="text-muted-foreground">Total</span>
			<span class="font-bold flex items-center">
				<IndianRupeeIcon size={16} />{globalCart.totalPrice}
			</span>
		</div>
	</Card.Footer>
</Card.Root>
