<template>
        <div class="p-[32px] w-[1430px]">
        <header class="flex items-center justify-between w-full mb-[18px]">
            <div class="text-[16px] font-medium text-[#757F8C] *:leading-[100%] flex items-center">
                Sell Ad: <h5 class="!text-[#1D1E20] ml-[3px]">AD-1258</h5>
                <span class="flex items-center gap-x-[8px] ml-[10px]">
                    <div class="bg-[#F97316] w-[6px] h-[6px] rounded-[3px]">
    
                    </div>
                    <div class="!text-[#1D1E20] text-[12px] font-medium">
                        Active
                    </div>
                </span>
            </div>
            <img src="/images/delivery/arrow-down.svg" alt="arrow down icon" 
                class="size-[30px]"
            />
        </header>
        <hr class="w-full h-[1px] text-[#EAECF2] mb-[48px]"/>
        <div class="w-full flex gap-x-[32px]">
            <div class="w-[434px] h-[576px] border-[1px] border-[#EAECF2] rounded-[12px] p-[20px]">
                <div class="border-[1px] border-[#DDDDDD] rounded-[10px] w-full h-[39px] pt-[12px] pl-[19px]
                    flex gap-x-[6px]
                ">
                    <img src="/images/delivery/eye-icon.svg" alt="eye icon" 
                        class="size-[20px]"
                    />
                    <small class="text-[12px] text-[#2D2D2D] font-medium">25 Views</small>
                </div>
                <hr class="w-full h-[1px] text-[#EAECF2] my-[12px]"/>
                <img src="/images/delivery/delivery-main-img.png" alt="delivery big box" 
                    class="w-[394px] h-[292px] mb-[12px]"
                />
                <div class="flex gap-x-[8px]">
                    <img v-for="deliveryBox of deliveryBoxes" :key="deliveryBox" 
                        :src="deliveryBox" alt="delivery boxes images"
                        class="h-[80px] w-[93px]"
                    />
                </div>
            </div>
            <div class="bg-[#FBFCFE] w-[434px] h-[576px] border-[1px] border-[#EAECF2] rounded-[12px] p-[20px]">
                <h5 class="font-semibold text-[14px] text-[#757F8C] mb-[12px]">Pick up & Delivery Details</h5>
                <hr class="w-full h-[1px] text-[#EAECF2] mt-[12px]"/>
                <div class="bg-white py-[12px] *:flex *:justify-between space-y-[12px]">
                    <div>
                        <p class="text-[14px] leading-[100%] text-[#757F8C]">Created at</p>
                        <p class="text-[14px] font-semibold text-[#1D1E20]">25th Aug 2025</p>
                    </div>
                    <div>
                        <p class="text-[14px] leading-[100%] text-[#757F8C]">Ad Expiry Date</p>
                        <p class="text-[14px] font-semibold text-[#1D1E20]">25th Aug 2027</p>
                    </div>
                    <div>
                        <p class="text-[14px] leading-[100%] text-[#757F8C]">Pickup Type</p>
                        <p class="text-[14px] font-semibold text-[#1D1E20]">From Sender&apos;s location</p>
                    </div>
                    <div>
                        <p class="text-[14px] leading-[100%] text-[#757F8C]">Delivery Type</p>
                        <p class="text-[14px] font-semibold text-[#1D1E20]">PP, Direct Contact</p>
                    </div>
                    <hr class="w-full h-[1px] text-[#EAECF2] my-[12px]"/>
                    <div>
                        <div class="space-y-[8px] bg-white">
                            <div class="flex items-center gap-x-[8px]">
                                <input type="radio" class="size-[16px]"/>
                                <p class="text-[#757F8C] text-[12px] font-medium leading-[100%]">Pick up Details:</p>
                            </div>
                            <p class="text-[#757F8C] font-medium leading-[160%] text-[14px]">
                                Name: <span class="!text-[#1D1E20]">Adebayo Ojoba</span></p>
                            <p class="text-[#757F8C] font-medium leading-[160%] text-[14px]">
                                Address: <span class="!text-[#1D1E20]">24 AKonwonjo Road, Egbeda, Alimoso</span></p>
                            <p class="text-[#757F8C] font-medium leading-[160%] text-[14px] mb-[12px]">
                                Phone Number: <span class="!text-[#1D1E20]">+2348037456908</span></p>
                        </div>
                    </div>
                </div>
                <hr class="w-full h-[1px] text-[#EAECF2] mb-[12px]" />
                <div class="flex justify-end">
                    <img src="/images/delivery/edit.svg" alt="edit icon" 
                        class="size-[20px]"
                    />
                </div>
            </div>
            <div class="bg-[#FBFCFE] w-[434px] h-[576px] border-[1px] border-[#EAECF2] rounded-[12px] p-[20px]">
                <h5 class="font-semibold text-[14px] text-[#757F8C] mb-[12px]">Package Details</h5>
                <hr class="w-full h-[1px] text-[#EAECF2] mt-[12px]"/>
                <div class="bg-white py-[12px] *:flex *:justify-between space-y-[12px]">
                    <div>
                        <p class="text-[14px] leading-[100%] text-[#757F8C]">Title</p>
                        <p class="text-[14px] font-semibold text-[#1D1E20]">New Samsung Galaxy S10</p>
                    </div>
                    <div>
                        <p class="text-[14px] leading-[100%] text-[#757F8C]">Category</p>
                        <p class="text-[14px] font-semibold text-[#1D1E20]">Electronics</p>
                    </div>
                    <div>
                        <p class="text-[14px] leading-[100%] text-[#757F8C]">Product category</p>
                        <p class="text-[14px] font-semibold text-[#1D1E20] text-right w-[154px]">Multi Category
                            (Petroleum/
                            Liquids/Chemicals/
                            Agricultural Produce)</p>
                    </div>
                    <hr class="w-full h-[1px] text-[#EAECF2] my-[12px]"/>
                    <div>
                        <div class="space-y-[8px] bg-white *:flex *:justify-between w-full">
                            <div>
                                <p class="text-[14px] leading-[100%] text-[#757F8C]">Package Weight</p>
                                <p class="text-[14px] font-semibold text-[#1D1E20]">5kg</p>
                            </div>
                            <div>
                                <p class="text-[14px] leading-[100%] text-[#757F8C]">Monetary Worth of Package</p>
                                <p class="text-[14px] font-semibold text-[#1D1E20]">60,000</p>
                            </div>
                            <div>
                                <p class="text-[14px] leading-[100%] text-[#757F8C]">Pickup preference</p>
                                <p class="text-[14px] font-semibold text-[#1D1E20]">No Vehicle</p>
                            </div>
                            <div>
                                <p class="text-[14px] leading-[100%] text-[#757F8C]">Delivery Fee Invoice Recipient</p>
                                <p class="text-[14px] font-semibold text-[#1D1E20]">Sender</p>
                            </div>
                        </div>
                    </div>
                </div>
                <hr class="w-full h-[1px] text-[#EAECF2] mb-[12px]" />
                <div class="flex justify-end">
                    <img src="/images/delivery/edit.svg" alt="edit icon" 
                        class="size-[20px]"
                    />
                </div>
            </div>
        </div>
        <DeliveryCustomers />
    </div>
</template>

<script setup>
const deliveryBoxes = ['/images/delivery/delivery-small-img-one.png', '/images/delivery/delivery-small-img-two.png',
    '/images/delivery/delivery-small-img-two.png', '/images/delivery/delivery-small-img-three.png'

]
</script>