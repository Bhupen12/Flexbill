<script lang="ts">
	import * as Card from '$lib/components/ui/card';
	import * as Field from '$lib/components/ui/field';
	import * as RadioGroup from '$lib/components/ui/radio-group';
	import { BanknoteIcon, CreditCardIcon, QrCodeIcon } from '@lucide/svelte';

	let mobile = $state<string>('');
	let selectedPaymentMethod = $state('cash');
</script>

<Card.Root class="bg-white">
	<Card.Content class="p-4 flex-1 overflow-y-auto scrollbar-hide">
		<Field.Set>
			<Field.Label>Payment:</Field.Label>
			<RadioGroup.Root bind:value={selectedPaymentMethod} class="flex">
				<Field.Field orientation="horizontal">
					<RadioGroup.Item value="cash" id="cash" />
					<Field.Label for="cash" class="font-normal">
						<BanknoteIcon class="h-3.5 w-3.5 text-muted-foreground" /> Cash
					</Field.Label>
				</Field.Field>
				<Field.Field orientation="horizontal">
					<RadioGroup.Item value="upi" id="upi" />
					<Field.Label for="upi" class="font-normal">
						<QrCodeIcon class="h-3.5 w-3.5 text-muted-foreground" /> UPI
					</Field.Label>
				</Field.Field>
				<Field.Field orientation="horizontal">
					<RadioGroup.Item value="card" id="card" />
					<Field.Label for="card" class="font-normal">
						<CreditCardIcon class="h-3.5 w-3.5 text-muted-foreground" /> Card
					</Field.Label>
				</Field.Field>
			</RadioGroup.Root>
		</Field.Set>
	</Card.Content>
</Card.Root>
