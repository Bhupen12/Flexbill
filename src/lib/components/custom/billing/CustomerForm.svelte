<script lang="ts">
	import * as Card from '$lib/components/ui/card';
	import * as Field from '$lib/components/ui/field';
	import * as InputGroup from '$lib/components/ui/input-group';
	import { Mail, Phone, User } from '@lucide/svelte';
	import DebouncedInput from '../DebouncedInput.svelte';

	let mobile = $state<string>('');
</script>

<Card.Root class="h-full flex flex-col min-h-0 gap-2 overflow-hidden bg-white">
	<Card.Header class="p-4 shrink-0 border-b [.border-b]:py-4 flex justify-between">
		<DebouncedInput value={mobile} placeholder="Enter Mobile" />
	</Card.Header>
	<Card.Content class="p-4 flex-1 overflow-y-auto scrollbar-hide">
		<Field.Group>
			<div class="grid grid-cols-1 gap-6 md:grid-cols-2">
				<Field.Set>
					<Field.Legend>Personal Details</Field.Legend>
					<div class="grid gap-4">
						<Field.Field>
							<Field.Label>Full Name</Field.Label>
							<InputGroup.Root>
								<InputGroup.Addon>
									<User class="size-4" />
								</InputGroup.Addon>
								<InputGroup.Input placeholder="e.g. John Doe" />
							</InputGroup.Root>
						</Field.Field>

						<Field.Field>
							<Field.Label>Email Address</Field.Label>
							<InputGroup.Root>
								<InputGroup.Addon>
									<Mail class="size-4" />
								</InputGroup.Addon>
								<InputGroup.Input type="email" placeholder="name@company.com" />
							</InputGroup.Root>
						</Field.Field>

						<Field.Field>
							<Field.Label>Phone Number</Field.Label>
							<InputGroup.Root>
								<InputGroup.Addon>
									<Phone class="size-4" />
								</InputGroup.Addon>
								<InputGroup.Input placeholder="+91..." />
							</InputGroup.Root>
						</Field.Field>
					</div>
				</Field.Set>
			</div>
		</Field.Group>
	</Card.Content>
</Card.Root>
