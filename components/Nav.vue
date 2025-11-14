<template>
        <header class="w-[1440px] h-[72px] flex">
            <div class="min-w-[262px] flex p-[20px] items-center gap-x-[10px] h-full">
                <img src="/images/logo-flex-delivery.png" alt="logo" 
                    class="w-[180px] h-[28px]"
                />
                <img src="/images/nav/arrow-left-line.svg" alt="arrow left line icon" 
                    class="size-[32px]"
                />
            </div>
            <div class="min-w-[1178px] h-full py-[16px] px-[48px] flex items-center">
                <div class="relative my-[2px]">
                    <img src="/images/nav/search-icon.svg" alt="search icon" 
                        class="absolute size-[16px] top-[15px] left-[12px]"
                    />
                    <input type="search" name="search" placeholder="Search for anything" 
                        class="min-h-[36px] min-w-[320px] rounded-[8px] px-[36px] py-[12px] bg-[#F9F9FA]
                        placeholder:text-[12px] placeholder:text-[#6D747A] text-[#6D747A]
                        text-[12px]
                        "
                    />
                </div>
                <div class="flex h-[40px] items-center ml-[150px]">
                    <div class="flex gap-x-[4px] items-center">
                        <img src="/images/nav/arrow-down-icon.svg" alt="arrow down icon" 
                            class="size-[16px]"
                        />
                        <small class="text-[14px] text-[#1D1E20] font-medium leading-[100%]">Quick actions</small>
                    </div>
                    <hr class="rotate-90 bg-[#EAECF2] h-[2px] w-[32px] border-0" />
                    <img src="/images/nav/bell-icon.svg" alt="bell icon" 
                        class="size-[20px]"
                    />
                    <hr class="rotate-90 bg-[#EAECF2] h-[2px] w-[32px] border-0" />
                    <div class="*:size-[40px] flex mx-[24px] w-[146px] mx-auto">
                        <img src="/images/nav/person-one.png" alt="user image" 
                            class="relative"
                        />
                        <img src="/images/nav/person-two.png" alt="user image"
                            class="relative -left-[12%]"
                        />
                        <img src="/images/nav/person-three.png" alt="user image"
                            class="relative -left-[24%]"
                        />
                        <img src="/images/nav/person-four.png" alt="user image"
                            class="relative -left-[36%]"
                        />
                        <img src="/images/nav/person-five.png" alt="user image"
                            class="relative -left-[48%]"
                        />
                    </div>
                    <hr class="rotate-90 bg-[#EAECF2] h-[2px] w-[32px] border-0" />
                    <div class="flex w-[230px]">
                        <div class="size-[40px] bg-[#F9F9FA] border-[2px] border-[#EAECF2]
                            flex items-center justify-center text-[16px] font-medium text-[#1D1E20]
                            rounded-[100px]
                        ">
                            BE
                        </div>
                        <div class="flex gap-x-[8px] flex-col ml-[8px]">
                            <small class="text-[14px] font-semibold text-[#0C1821]">e6rhrdfbrdsb ergeteb</small>
                            <small class="bg-[#F9F9FA] rounded-[2px] text-[11px] 
                                h-[16px] w-[44px] flex items-center justify-center
                            text-[#1D1E20]">ADMIN</small>
                        </div>
                        <img src="/images/nav/chevron-down.svg" alt="chevron down icon" 
                            class="my-[10px] ml-[8px]"
                        />
                    </div>
                </div>
            </div>
        </header>
</template>

<script setup>

</script>