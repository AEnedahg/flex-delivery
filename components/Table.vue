<template>
    <table class="mt-[24px] block bg-white">
        <thead class="my-[32px] pr-[24px]">
            <tr class="*:text-[14px] *:font-semibold *:leading-[100%] *:text-[#757F8C] *:text-left
             *:py-[24px]
            ">
                <th class="px-[24px]">
                    <input type="checkbox" name="table header" 
                        class="border-[1px] border-[#BBBBBC]"
                    />
                </th>
                <th class="w-[54px]">Ad ID</th>
                <th class="w-[126px]">Seller Name</th>
                <th class="w-[115px]">Asking Price</th>
                <th class="w-[113px]">Item Location</th>
                <th class="w-[92px]">Selling Mode</th>
                <th class="w-[92px]">Add Title</th>
                <th class="w-[126px]">Creation Date</th>
                <th class="w-[90px]">Status</th>
                <th class="w-[85px]">Actions</th>
            </tr>
        </thead>
        <tbody class="space-y-[20px]">
            <tr v-for="tableItem of tableItems" :key="tableItem.adId"
                class="mb-[20px] *:text-[12px] *:text-[#1D1E20] *:leading-[100%] *:font-medium
                     bg-[#F9F9FA] *:text-left *:py-[24px] mb-[20px]"
            >
                <td class="px-[24px]"><input type="checkbox" name="table item" 
                        class="border-[1px] border-[#BBBBBC]"
                    /></td>
                <td class="w-[54px]">{{ tableItem.adId }}</td>
                <td class="w-[126px]">{{ tableItem.sellerName }}</td>
                <td class="w-[115px]" v-html="tableItem.askingPrice"></td>
                <td class="w-[120px]" v-html="tableItem.itemLocation"></td>
                <td class="w-[100px]">{{ tableItem.sellingMode }}</td>
                <td class="w-[92px]">{{ tableItem.adTitle }}</td>
                <td class="w-[126px]">{{ tableItem.creationDate }}</td>
                <td class="w-[90px] flex items-center gap-x-[8px] pt-[40px]">
                    <div class="bg-[#FFB020] w-[6px] h-[6px] rounded-[3px]">

                    </div>
                    {{ tableItem.status }}
                </td>
                <td class="w-[85px] pr-[24px]">
                    <button class="bg-white border-[1px] border-[#BBBBBC] py-[8px] px-[16px]
                        flex gap-x-[8px] justify-center rounded-[4px]
                    ">
                        <img src="/images/main/more-square.svg" alt="more square icon" 
                            class="size-[16px]"
                        />
                     {{ tableItem.actions }}   
                    </button>
                </td>
            </tr>
        </tbody>
    </table>
</template>

<script setup>
const tableItems = [
    {
        adId: 3,
        sellerName: 'sdvfa vfv ydfIgwe',
        askingPrice: '&#8358;1,000',
        itemLocation: 'Egbeda',
        sellingMode: 'P. Protection, D. Contact',
        adTitle: 'Used Iphone 12',
        creationDate: '12th Oct. 2025',
        status: 'Pending',
        actions: 'MORE'
    },{
        adId: 556,
        sellerName: 'asdv sf',
        askingPrice: '&#8358;1,000',
        itemLocation: 'Egbeda',
        sellingMode: 'P. Protection, D. Contact',
        adTitle: 'New Fan Bosch',
        creationDate: '12th Oct. 2025',
        status: 'Pending',
        actions: 'MORE'
    },{
        adId: 88,
        sellerName: 'Jude ehstnzhd',
        askingPrice: '&#8358;1,000',
        itemLocation: 'Egbeda',
        sellingMode: 'Payment Protection',
        adTitle: 'Fairly Used phone',
        creationDate: '12th Oct. 2025',
        status: 'Pending',
        actions: 'MORE'
    },{
        adId: 89,
        sellerName: 'v svs<v',
        askingPrice: '&#8358;1,000',
        itemLocation: 'Egbeda',
        sellingMode: 'P. Protection, D. Contact',
        adTitle: 'Car Tyres',
        creationDate: '12th Oct. 2025',
        status: 'Pending',
        actions: 'MORE'
    },{
        adId: 8,
        sellerName: 'v svs<v',
        askingPrice: '&#8358;1,000',
        itemLocation: 'Egbeda',
        sellingMode: 'Direct Contact',
        adTitle: "Children's Cloth",
        creationDate: '12th Oct. 2025',
        status: 'Pending',
        actions: 'MORE'
    },{
        adId: 9,
        sellerName: 'reahbrg',
        askingPrice: '&#8358;1,000',
        itemLocation: 'Egbeda',
        sellingMode: 'P. Protection, D. Contact',
        adTitle: "Used Curtains",
        creationDate: '12th Oct. 2025',
        status: 'Pending',
        actions: 'MORE'
    },{
        adId: 97,
        sellerName: 'estdgn h',
        askingPrice: '&#8358;1,000',
        itemLocation: 'Egbeda',
        sellingMode: 'Payment Protection',
        adTitle: "Used Fridge",
        creationDate: '12th Oct. 2025',
        status: 'Pending',
        actions: 'MORE'
    },{
        adId: 4,
        sellerName: 'stghgfj',
        askingPrice: '&#8358;1,000',
        itemLocation: 'Egbeda',
        sellingMode: 'Payment Protection',
        adTitle: "New Freezer",
        creationDate: '12th Oct. 2025',
        status: 'Pending',
        actions: 'MORE'
    },{
        adId: 76,
        sellerName: 'srtgfx',
        askingPrice: '&#8358;1,000',
        itemLocation: 'Egbeda',
        sellingMode: 'Payment Protection',
        adTitle: "New Iphone XR",
        creationDate: '12th Oct. 2025',
        status: 'Pending',
        actions: 'MORE'
    },{
        adId: 78,
        sellerName: 'sdtbrgf',
        askingPrice: '&#8358;1,000',
        itemLocation: 'Egbeda',
        sellingMode: 'Direct Contact',
        adTitle: "New Watch",
        creationDate: '12th Oct. 2025',
        status: 'Pending',
        actions: 'MORE'
    },
]
</script>