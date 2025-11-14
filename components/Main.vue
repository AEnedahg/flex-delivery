<template>
        <div class="flex">
            <Aside />
        <section class="bg-[#F9F9FA] p-[48px] w-[1200px] h-[250vh]">
        <header class="flex justify-between items-center mb-[27px]">
            <h3 class="text-[20px] font-semibold text-[#1D1E20] leading-[100%]">Marketplace</h3>
            <div class="flex items-center gap-x-[10px]">
                <img src="/images/main/export-icon.svg" alt="export icon" 
                    class="size-[20px]"
                />
                <small class="text-[#1D1E20] font-medium text-[14px] leading-[100%]">Export</small>
            </div>
        </header>
        <div class="rounded-[8px] bg-white border-[1px] border-[#EAECF2] w-full h-full py-[32px] px-[28px]">
            <div>
                <h5 class="font-semibold text-[16px] leading-[100%] text-[#1D1E20] mb-[16px]">Overview</h5>
                <div class="grid grid-cols-4 grid-rows-1">
                    <div v-for="overviewItem of overviewList" :key="overviewItem.id"
                        :class="['col-span-1 row-span-1 pl-[16px] flex flex-col gap-y-[10px]',
                            overviewItem.id == 1 || overviewItem.id == 2 || overviewItem.id == 3 ? 'border-r-[1px] border-[#E7E8E9]' : 'border-none'
                        ]"
                    >
                        <small class="text-[12px] leading-[100%] text-[#757F8C]">{{ overviewItem.title }}</small>
                        <small class="text-[12px] text-[#1D1E20] font-semibold leading-[100%]">{{ overviewItem.number }}</small>
                    </div>
                </div>
            </div>
            <hr class="w-full h-[1px] text-[#EAECF2] my-[24px]" />
            <div class="flex justify-between">
                <div class="relative">
                    <input type="search" placeholder="Search assets" name="search" 
                        class="pl-[38px] pt-[14px] pb-[12px] border-[1px] border-[#EAECF2] 
                        w-[288px] h-[40px] rounded-[8px]
                        placeholder:text-[12px] placeholder:text-[#6D747A] text-[#6D747A]
                        text-[12px] placeholder:font-lato
                        "
                    />
                    <img src="/images/main/search-normal.svg" alt="search icon" 
                        class="absolute top-[12px] left-[12px]
                        "
                    />
                </div>
                <div class="flex items-center">
                    <div class="text-[12px] font-semibold leading-[100%] text-[#1D1E20] inline-block
                        mr-[24px]
                    ">
                        Reset
                    </div>
                    <div v-for="functionItem of functionList" :key="functionItem.id"
                        :class="['flex items-center',
                            functionItem.id == 4 ? 'border-[1px] rounded-[8px] border-[#EAECF2] py-[8px]' : ''
                        ]"
                    >
                        <img :src="functionItem.img" alt="function icon" 
                            :class="['size-[20px] inline-block mr-[10px]',
                                functionItem.id == 4 ? 'ml-[16px]' : ''
                            ]"
                        />
                        <small class="text-[12px] font-semibold leading-[100%] text-[#1D1E20] inline-block mr-[24px]">
                            {{ functionItem.title }}
                        </small>
                    </div>
                </div>
            </div>
            <form class="pt-[24px] pb-[20px] px-[20px] w-full bg-[#FBFCFE] mt-[24px] border-[1px] border-[#EAECF2]
                rounded-[6px]
            ">
                <h5 class="font-bold text-[#3D464D] text-[15px] leading-[100%] mb-[20px]">Advanced filter</h5>
                <div class="flex gap-x-[20px]">
                    <div v-for="filterOneItem of filterOneList" :key="filterOneItem.id"
                    >
                        <div>
                            <label 
                                class="text-[#3D464D] text-[12px] leading-[100%] font-medium
                                block
                                mb-[11px]"
                            :for="filterOneItem.id">{{ filterOneItem.label }}</label>
                            <div class="relative">
                                <input type="search" :name="filterOneItem.label" :id="filterOneItem.id"
                                    class="placeholder:text-[#757F8C] placeholder:text-[12px] border-[1px]
                                    rounded-[6px] border-[#EAECF2] py-[11px] px-[12px] w-[231px] bg-white
                                    text-[#757F8C] text-[12px]
                                    "
                                     placeholder="Any"
                                />
                                <img 
                                    class="absolute top-[12px] right-[12px]"
                                src="/images/main/chevron-down-black.svg" alt="chevron black" 
                                />
                            </div>
                        </div>
                    </div>
                </div>
                <div class="mt-[20px] flex gap-x-[20px]">
                    <div>
                        <label 
                            class="text-[#3D464D] text-[12px] leading-[100%] font-medium block mb-[11px]"
                        >Price Range</label>
                        <div class="flex gap-x-[20px]">
                            <div v-for="priceRangeItem of priceRangeList" :key="priceRangeItem.id">
                                <div>
                                    <input type="text" :name="priceRangeItem.name"
                                        class="placeholder:text-[#757F8C] placeholder:text-[12px] border-[1px]
                                        rounded-[6px] border-[#EAECF2] py-[11px] px-[12px] w-[231px] bg-white
                                        text-[#757F8C] text-[12px]
                                        "
                                            :placeholder="priceRangeItem.name"
                                    />
                                </div>
                            </div>
                        </div>
                    </div>
                    <div>
                        <label 
                            class="text-[#3D464D] text-[12px] leading-[100%] font-medium block mb-[11px]"
                        >Creation Date Range</label>
                        <div class="flex gap-x-[20px]">
                            <div v-for="dateRangeItem of dateRangeList" :key="dateRangeItem.id">
                                <div class="relative">
                                    <input type="text" :name="dateRangeItem.name"
                                        class="placeholder:text-[#757F8C] placeholder:text-[12px] border-[1px]
                                        rounded-[6px] border-[#EAECF2] py-[11px] px-[12px] w-[231px] bg-white
                                        text-[#757F8C] text-[12px]
                                        "
                                            :placeholder="dateRangeItem.name"
                                    />
                                    <img src="/images/main/date-icon.svg" alt="date icon" 
                                        class="size-[20px] absolute top-[10px] right-[20px]"
                                    />
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="mt-[20px]">
                    <button class="text-[12px] font-medium leading-[100%] text-[#3D464D] rounded-[8px]
                        border-[1px] border-[#EAECF2] p-[8px] mr-[8px]
                    ">Reset</button>
                    <button class="text-[12px] font-medium leading-[100%] text-white rounded-[8px]
                        bg-[#F97316] p-[8px]">Apply filter</button>
                </div>
            </form>
            <Table />
            <Footer />
        </div>
    </section>
        </div>
</template>

<script setup>
const priceRangeList = [
    {
        id: 1,
        name: "From: Minimum Amount", 
    },
    {
        id: 2,
        name: "To: Maximum Amount", 
    }
]
const dateRangeList = [
    {
        id: 1,
        name: 'From dd/mm/yyyy:'
    },
    {
        id: 2,
        name: 'To dd/mm/yyyy:'
    }
]
const filterOneList = [
    {
        id: 1,
        label: 'Item Title'
    },
    {
        id: 2,
        label: 'Location'
    },
    {
        id: 3,
        label: 'Ad Selling Mode'
    },
    {
        id: 4,
        label: 'Status'
    }
]
const overviewList = [
    {
        id: 1,
        title: 'Total created',
        number: 107,
        hr: true
    },
    {
        id: 2,
        title: 'Total active',
        number: 70,
        hr: true
    },
    {
        id: 3,
        title: 'Total Sold with Payment Protection',
        number: 27,
        hr: true
    },
    {
        id: 4,
        title: 'Total Sold w/o Payment Protection',
        number: 10
    }
]
const functionList = [
    {
        id: 1,
        title: 'Sort',
        img: '/images/main/sort-icon.svg'
    },
    {
        id: 2,
        title: 'Advanced filter',
        img: '/images/main/filter-icon.svg'
    },
    {
        id: 3,
        title: 'Select Columns',
        img: '/images/main/columns.svg'
    },
    {
        id: 4,
        title: 'Date',
        img: '/images/main/date-icon.svg'
    }
]
</script>