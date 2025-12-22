<script lang="ts">
	import CartSummary from "$lib/components/custom/billing/CartSummary.svelte";
	
	import { Badge } from "$lib/components/ui/badge";
	import { Button } from "$lib/components/ui/button";
	import { Card, CardContent, CardFooter, CardHeader, CardTitle } from "$lib/components/ui/card";
	import { Input } from "$lib/components/ui/input";
	import { Label } from "$lib/components/ui/label";
	import { Separator } from "$lib/components/ui/separator";
	import * as Sheet from '$lib/components/ui/sheet';
	import { Tabs, TabsList, TabsTrigger } from "$lib/components/ui/tabs";
	import { Banknote, CreditCard, QrCode, Search, ShoppingCart } from "@lucide/svelte";

	// Runes
	let paymentMethod = $state("upi");
	let isCartOpen = $state(false);
</script>

<div class="flex h-full w-full flex-col gap-2 p-2 pb-20 md:pb-2 overflow-hidden">
	
	<div class="grid flex-1 grid-cols-1 gap-2 overflow-hidden md:grid-cols-4 min-h-0">
		
		<div class="hidden md:flex flex-col h-full overflow-hidden col-span-1">
			<Card class="flex h-full flex-col shadow-sm border-muted-foreground/20">
				<CardHeader class="bg-muted/50 p-3 py-2 shrink-0">
					<CardTitle class="text-sm font-semibold">Cart Summary</CardTitle>
				</CardHeader>
				<CardContent class="flex-1 overflow-y-auto p-0">
					<CartSummary />
				</CardContent>
			</Card>
		</div>

		<div class="flex flex-col gap-2 overflow-hidden md:col-span-3 h-full min-h-0">
			
			<Card class="flex flex-1 flex-col shadow-sm overflow-hidden border-muted-foreground/20">
				<CardHeader class="bg-muted/20 p-3 py-2 shrink-0">
					<div class="flex items-center justify-between">
						<CardTitle class="text-sm font-semibold">Customer Details</CardTitle>
						<Badge variant="outline" class="text-xs px-1 py-0 h-5">New</Badge>
					</div>
				</CardHeader>
				
				<CardContent class="p-3 overflow-y-auto">
					<div class="grid gap-3">
						<div class="flex items-end gap-2">
							<div class="grid w-full max-w-sm gap-1">
								<Label for="phone" class="text-xs">Phone Number</Label>
								<div class="relative">
									<Search class="absolute left-2 top-2 h-3.5 w-3.5 text-muted-foreground" />
									<Input id="phone" type="tel" placeholder="Search..." class="h-8 pl-8 text-sm" />
								</div>
							</div>
							<Button variant="secondary" size="sm" class="h-8">Search</Button>
						</div>

						<Separator />

						<div class="grid grid-cols-12 gap-3">
							<div class="col-span-6 grid gap-1">
								<Label for="name" class="text-xs">Name <span class="text-red-500">*</span></Label>
								<Input id="name" class="h-8 text-sm" placeholder="Name" />
							</div>
							<div class="col-span-6 grid gap-1">
								<Label for="email" class="text-xs">Email</Label>
								<Input id="email" type="email" class="h-8 text-sm" placeholder="Email" />
							</div>
							<div class="col-span-3 grid gap-1">
								<Label for="dob" class="text-xs">DOB</Label>
								<Input id="dob" type="date" class="h-8 text-sm px-2" />
							</div>
							<div class="col-span-3 grid gap-1">
								<Label for="age" class="text-xs">Age</Label>
								<Input id="age" type="number" class="h-8 text-sm" placeholder="--" />
							</div>
							<div class="col-span-6 grid gap-1">
								<Label for="address" class="text-xs">Address</Label>
								<Input id="address" class="h-8 text-sm" placeholder="Address" />
							</div>
							<div class="col-span-3 grid gap-1">
								<Label for="state" class="text-xs">State</Label>
								<Input id="state" class="h-8 text-sm" placeholder="State" />
							</div>
							<div class="col-span-3 grid gap-1">
								<Label for="pincode" class="text-xs">Pin</Label>
								<Input id="pincode" class="h-8 text-sm" placeholder="Pin" />
							</div>
						</div>
					</div>
				</CardContent>
			</Card>

			<Card class="shadow-sm shrink-0 border-muted-foreground/20 hidden md:block">
				<CardContent class="p-3 pb-2">
					<Tabs bind:value={paymentMethod} class="w-full">
						<TabsList class="grid w-full grid-cols-3 h-8">
							<TabsTrigger value="card" class="text-xs h-7 gap-2">
                                <CreditCard class="h-3.5 w-3.5"/> Card
                            </TabsTrigger>
							<TabsTrigger value="upi" class="text-xs h-7 gap-2">
                                <QrCode class="h-3.5 w-3.5"/> UPI
                            </TabsTrigger>
							<TabsTrigger value="cash" class="text-xs h-7 gap-2">
                                <Banknote class="h-3.5 w-3.5"/> Cash
                            </TabsTrigger>
						</TabsList>
					</Tabs>
				</CardContent>
				<CardFooter class="flex items-center justify-between border-t bg-muted/40 p-3">
					<div class="flex items-baseline gap-2">
						<span class="text-xs text-muted-foreground uppercase font-bold">Total:</span>
						<span class="text-xl font-bold leading-none">₹ 1,250</span>
					</div>
					<Button size="sm" class="w-32 font-semibold h-9">
						Confirm
					</Button>
				</CardFooter>
			</Card>

		</div>
	</div>
</div>

<div class="fixed bottom-0 left-0 right-0 z-50 border-t bg-background p-4 md:hidden">
	<div class="flex items-center gap-4">
		<Sheet.Root bind:open={isCartOpen}>
			<Sheet.Trigger>
				<Button variant="outline" size="icon" class="relative h-12 w-12 shrink-0">
					<ShoppingCart class="h-5 w-5" />
					<Badge variant="destructive" class="absolute -right-2 -top-2 h-5 w-5 justify-center rounded-full p-0 text-[10px]">
						3
					</Badge>
				</Button>
			</Sheet.Trigger>
			<Sheet.Content side="bottom" class="flex flex-col h-[85vh] p-0 gap-0">
				<div class="flex items-center justify-center p-3 border-b">
					<div class="h-1 w-10 rounded-full bg-muted"></div>
				</div>
				<div class="flex-1 flex flex-col overflow-hidden w-full p-4">
					<CartSummary />
				</div>
			</Sheet.Content>
		</Sheet.Root>

		<Button size="lg" class="flex-1 text-base font-medium">
			Pay & Confirm
			<span class="ml-2 border-l border-primary-foreground/20 pl-2 text-sm opacity-80">
				₹1,250
			</span>
		</Button>
	</div>
</div>