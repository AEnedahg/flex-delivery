<template>
        <div class="w-[1430px] px-[32px]">
        <hr class="text-[#EAECF2] h-[1px] w-full py-[48px]" />
        <div class="flex gap-x-[32px]">
            <div>
                <div class="w-[434px] h-[325px] border-[1px]
                    border-[#EAECF2]
                bg-[#FBFCFE] px-[20px] pt-[25px] rounded-[12px]">
                    <p class="text-[#757F8C] font-semibold text-[14px]">Seller</p>
                    <hr class="text-[#EAECF2] h-[1px] w-full mt-[12px]" />
                    <div class="flex mt-[12px] bg-white gap-x-[16px]">
                        <div class="h-[78px] w-[46px] flex items-center justify-center">
                            <img src="/images/delivery/person.png" alt="customer image" 
                                class="size-[46px]"
                            />
                        </div>
                        <div>
                            <p class="text-black text-[16px] font-semibold">Bright Azu - Sender</p>
                            <div class="flex">
                                <div class="flex">
                                    <img v-for="n in 4" :key="n" 
                                        src="/images/delivery/full-star.png" alt="full star icon" 
                                            class="size-[20px] inline"
                                    />
                                    <img src="/images/delivery/half-star.png" alt="half star icon"
                                        class="size-[20px] inline"
                                    />
                                </div>
                                <p>4.6</p>
                            </div>
                            <div class="flex gap-x-[8px] items-center mt-[8px]">
                                <img 
                                class="w-[22px] h-[32px]"
                                src="/images/delivery/call-icon.png" alt="call icon" />
                                <img 
                                class="size-[25px]"
                                src="/images/delivery/email-icon.png" alt="email icon" />
                                <img
                                    class="size-[20px]"
                                src="/images/delivery/contact-icon.png" alt="contact icon" />
                                <img class="size-[25px]" 
                                src="/images/delivery/house-icon.png" alt="house icon" />
                                <img class="size-[20px]" 
                                src="/images/delivery/building-icon.png" alt="building icon" />
                            </div>
                        </div>
                    </div>
                    <div class="flex w-full items-center pt-[12px] bg-white"> 
                        <h5 class="text-[14px] text-[#757F8C] font-medium w-[119px]">Dispatch Details</h5>
                        <hr class="text-[#EAECF2] h-[1px] w-[263px]" />
                    </div>
                </div>
            </div>
            <div>
                <div class="w-[434px] h-[325px] border-[1px]
                    border-[#EAECF2]
                bg-[#FBFCFE] px-[20px] pt-[25px] rounded-[12px]">
                    <p class="text-[#757F8C] font-semibold text-[14px]">Buyer</p>
                    <hr class="text-[#EAECF2] h-[1px] w-full mt-[12px]" />
                    <div class="flex mt-[12px] bg-white gap-x-[16px]">
                        <div class="h-[78px] w-[46px] flex items-center justify-center">
                            <img src="/images/delivery/person.png" alt="customer image" 
                                class="size-[46px]"
                            />
                        </div>
                        <div>
                            <p class="text-black text-[16px] font-semibold">Bright Azu - Receiver</p>
                            <div class="flex">
                                <div class="flex">
                                    <img v-for="n in 4" :key="n" 
                                        src="/images/delivery/full-star.png" alt="full star icon" 
                                            class="size-[20px] inline"
                                    />
                                    <img src="/images/delivery/half-star.png" alt="half star icon"
                                        class="size-[20px] inline"
                                    />
                                </div>
                                <p>4.6</p>
                            </div>
                            <div class="flex gap-x-[8px] items-center mt-[8px]">
                                <img 
                                class="w-[22px] h-[32px]"
                                src="/images/delivery/call-icon.png" alt="call icon" />
                                <img 
                                class="size-[25px]"
                                src="/images/delivery/email-icon.png" alt="email icon" />
                                <img
                                    class="size-[20px]"
                                src="/images/delivery/contact-icon.png" alt="contact icon" />
                                <img class="size-[25px]" 
                                src="/images/delivery/house-icon.png" alt="house icon" />
                                <img class="size-[20px]" 
                                src="/images/delivery/building-icon.png" alt="building icon" />
                            </div>
                        </div>
                    </div>
                    <div class="flex w-full items-center pt-[12px] bg-white"> 
                        <h5 class="text-[14px] text-[#757F8C] font-medium w-[119px]">Purchase Details</h5>
                        <hr class="text-[#EAECF2] h-[1px] w-[263px]" />
                    </div>
                     <div class="bg-white py-[12px] *:flex *:justify-between space-y-[12px]">
                        <div>
                            <p class="text-[14px] leading-[100%] text-[#757F8C]">Purchase Date</p>
                            <p class="text-[14px] font-semibold text-[#1D1E20]">25th Aug 2025</p>
                        </div>
                        <div>
                            <p class="text-[14px] leading-[100%] text-[#757F8C]">Purchase mode</p>
                            <p class="text-[14px] font-semibold text-[#1D1E20]">Purchase Protection</p>
                        </div>
                        <div>
                            <p class="text-[14px] leading-[100%] text-[#757F8C]">Linked Delivery Job</p>
                            <p class="text-[14px] font-semibold text-[#1D1E20]">PP-5698</p>
                        </div>
                    </div>
                </div>
            </div>
            <div>
                <div class="w-[434px] h-[325px] border-[1px]
                    border-[#EAECF2]
                bg-[#FBFCFE] px-[20px] pt-[25px] rounded-[12px]">
                    <div class="w-[360px] h-[21px] ml-[20px] mt-[64px] bg-white">
                    </div>
                </div>
            </div>
        </div>
    </div>
    <div class="w-[1430px] h-[94px] p-[32px] flex justify-between mt-[60px]">
        <p class="font-medium text-[#757F8C]">Views</p>
        <img src="/images/delivery/arrow-down.svg" alt="arrow down icon" />
    </div>
</template>

<script setup>

</script>